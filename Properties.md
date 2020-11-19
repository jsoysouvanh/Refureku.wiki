## Overview
Properties are additional data that can be attached to any entity through the reflection macro. You can read more about  [how to add new properties here](https://github.com/jsoysouvanh/Kodgen#properties--propertyrules).

```cpp
#pragma once

#include "Generated/Example.rfk.h"

class RFKClass(CustomSimpleProperty, CustomComplexProperty(SubProp1, SubProp2)) ExampleClass
{
    ExampleClass_GENERATED
};

enum class RFKEnum(EnumProp) ExampleEnum
{
    EnumValue1 = 0,
    EnumValue2 RFKEnumVal(EnumValueProp) = 1
};

File_GENERATED
```

And we can retrieve properties like so:

```cpp
#include "Example.h"

//...

rfk::Class const& classArchetype = ExampleClass::staticGetArchetype();

//Iterate over all simple properties
for (rfk::SimpleProperty const& simpleProp : classArchetype.properties.simpleProperties)
    std::cout << simpleProp.mainProperty << std::endl;

//Iterate over all complex properties
for (rfk::ComplexProperty const& complexProp : classArchetype.properties.complexProperties)
    std::cout << complexProp.mainProperty << std::endl;

//Check if an entity has a specific simple or complex property
if (rfk::SimpleProperty const* simpleProp = classArchetype.properties.getSimpleProperty("CustomSimpleProperty"))
{
    //Do something
}

if (rfk::ComplexProperty const* complexProp = classArchetype.properties.getComplexProperty("CustomComplexProperty"))
{
    //Iterate over all subproperties of a chosen complex property
    for (std::string const& subprop : complexProp->subProperties)
    {
        //Do something with subprops
    }

    //Helpers to retrieve a subproperty as int, uint, float or string
    complexProp->getInt32(0u);	//0 means the first subproperty
    //This call actually throws an exception because can't convert SubProp1 to an int.
}
```

It can be really useful when you want to adapt behaviors depending on specific properties (for a game engine editor for example).

## Builtin Properties
- [ParseAllNested](https://github.com/jsoysouvanh/Kodgen#parseallnested)
- [CustomInstantiator](#custominstantiator-method)

### CustomInstantiator (Method)
CustomInstantiator is used to provide custom ways of instantiating a struct or class through the rfk::Struct::makeInstance method. By default, we can only call this method without parameters (it will call the default constructor if it is not deleted, otherwise the method will return nullptr). Using the CustomInstantiator property, we can write the following:

```cpp
#pragma once

#include <iostream>

#include "Generated/ExampleClass.rfk.h"

class RFKClass() ExampleClass
{
    protected:
        RFKMethod(CustomInstantiator)
        static ExampleClass* customInstantiateMethod(int i, float f)
        {
            std::cout << "Use customInstantiateMethod(int i, float f)" << std::endl;

            return new ExampleClass(i, f);
        }

    public:
        ExampleClass() = delete;
        ExampleClass(int i, float f) {  }

    ExampleClass_GENERATED
};

File_GENERATED
```

```cpp
#include "ExampleClass.h"

//...

rfk::Class const& c = ExampleClass::staticGetArchetype();

/**
*    Return nullptr because ExampleClass is not default constructible.
*    However, if we define a CustomInstantiator tagged method which takes no argument,
*    it will be used.
*/
ExampleClass* instance1 = c.makeInstance<ExampleClass>();

//ExampleClass will be instantiated through customInstantiateMethod
ExampleClass* instance2 = c.makeInstance<ExampleClass>(42, 3.14f);

delete instance1;
delete instance2;
```

>**Note:** A CustomInstantiator tagged method **MUST** be static and return a pointer to the outer class. If the method doesn't fulfill those requirements, the compilation will fail with an explicit error message.
