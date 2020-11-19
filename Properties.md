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
