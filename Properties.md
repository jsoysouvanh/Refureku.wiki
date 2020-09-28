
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

### Overview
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

### Builtin Properties
- [Kodgen Properties](https://github.com/jsoysouvanh/Kodgen#builtin-properties)
- [DynamicGetArchetype](#dynamicgetarchetype-struct--class)
- [CustomInstantiator](#custominstantiator-method)

#### DynamicGetArchetype (Struct / Class)
DynamicGetArchetype is a simple property which should be specified when a class or struct should override the getArchetype() method declared by rfk::ReflectedObject. It allows to retrieve the archetype of a reflected class instance through a virtual call to classInstance->getArchetype().

```cpp
#pragma once

#include <Refureku/ReflectedObject.h>

#include "Generated/ExampleClass.rfk.h"

class RFKClass(DynamicGetArchetype) ExampleClassBase : public rfk::ReflectedObject
{
    ExampleClassBase_GENERATED
};

//DynamicGetArchetype MUST be specified even if it doesn't inherit directly from rfk::ReflectedObject
class RFKClass(DynamicGetArchetype) ExampleClass : public ExampleClassBase
{
    ExampleClass_GENERATED
};

File_GENERATED
```

```cpp
#include <Refureku/TypeInfo/Database.h>

//...

rfk::ReflectedObject* ecb = rfk::Database::getClass("ExampleClassBase")->makeInstance<rfk::ReflectedObject>();
rfk::ReflectedObject* ec = rfk::Database::getClass("ExampleClass")->makeInstance<rfk::ReflectedObject>();

std::cout << ecb->getArchetype().name << std::endl;    //Prints ExampleClassBase
std::cout << ec->getArchetype().name << std::endl;    //Prints ExampleClass

delete ecb;
delete ec;
```

> DynamicGetArchetype must be specified eventhough ExampleStruct doesn't directly inherit from rfk::ReflectedObject. If not specified, calling getArchetype on an instance of ExampleClass will call the parent implementation, which will return ExampleClassBase archetype.

#### CustomInstantiator (Method)
CustomInstantiator is used to provide custom ways of instantiating a struct or class through the rfk::Struct::makeInstance method. By default, we can only call this method without parameters (it will call the default constructor if it is not deleted, otherwise the method will return nullptr). Using the CustomInstantiator property, we can write the following:

```cpp
#pragma once

#include <iostream>

#include "Generated/ExampleClass.rfk.h"

class RFKClass() ExampleClass
{
    protected:
        RFKMethod(CustomInstantiator)
        static void* customInstantiateMethod(int i, float f)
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

>**Note:** A CustomInstantiator tagged method **MUST** be static and return void*. If the method doesn't fulfill those requirements, an error will be thrown by the parser/generator.
