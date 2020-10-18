The Class and Struct classes inherit from Archetype and contain additional data such as fields and methods. Class and Struct are not different from each other in the current library implementation but are still separated to allow further development.

## Reflect classes and structs:
```cpp
//ExampleClass.h
#pragma once

#include "Generated/ExampleClass.rfk.h"

struct RFKStruct() ExampleStruct
{
    ExampleStruct_GENERATED
};

class RFKClass() ExampleClass
{
    ExampleClass_GENERATED
};

File_GENERATED
```

## Retrieve structs/classes metadata:

Method 1: From the concrete struct/class type
```cpp
#include "ExampleClass.h"

//...

rfk::Struct const& s = ExampleStruct::staticGetArchetype();
rfk::Class const& c = ExampleClass::staticGetArchetype();
```

Method 2: From the struct/class name:
```cpp
#include <Refureku/Refureku.h>
//Don't need to include ExampleClass.h, however ExampleClass.h must be included somewhere in the program

//...

rfk::Struct const* s = rfk::Database::getStruct("ExampleStruct");
rfk::Class const* c = rfk::Database::getClass("ExampleClass");
```

Method 3: From an instance of the struct/class, when this class inherits directly or indirectly from rfk::ReflectedObject, and has the [DynamicGetArchetype property](#dynamicgetarchetype-struct--class):  

```cpp
//ExampleStruct.h
#pragma once

#include "Generated/ExampleStruct.rfk.h"

struct RFKStruct(DynamicGetArchetype) ExampleStruct : public rfk::ReflectedObject
{
    ExampleStruct_GENERATED
};

FILE_GENERATED
```

```cpp
//.cpp
#include <iostream>

#include "ExampleStruct.h"

//...

//Create an instance of ExampleStruct somewhere in the program, and store it in a rfk::ReflectedObject*
rfk::Struct const& s = ExampleStruct::staticGetArchetype();
rfk::ReflectedObject* instance = s.makeInstance<rfk::ReflectedObject>();

//...

//Get the metadata of the object through getArchetype()
rfk::Struct const& s2 = instance->getArchetype();

std::cout << std::boolalpha << (&s == &s2) << std::endl; //true
```

## Available information
In rfk::Struct and rfk::Class, you have access to the following fields:
- id: unique id of this archetype
- name: name of the struct/class
- memorySize: size in bytes of an instance of this struct/class
- properties: all the simple and complex properties attached to this struct/class
- directParents: all reflected types this struct/class directly inherits from
- children: all structs/classes which inherit directly or indirectly from this struct/class
- fields: all fields contained in this struct/class, including inherited fields (even private ones)
- staticFields: all static fields contained in this struct/class, including inherited static fields (even private ones)
- methods: all methods declared in this struct/class
- staticMethods: all static methods declared in this struct/class

## Available methods

Consider this header file:
```cpp
//ExampleStruct.h
#pragma once

struct RFKStruct() ExampleStructBase
{
    ExampleStructBase_GENERATED
};

struct RFKStruct() ExampleStruct : public ExampleStructBase
{
    protected:
        struct RFKStruct() NestedStruct
        {
            NestedStruct_GENERATED
        };

    ExampleStruct_GENERATED
};

FILE_GENERATED
```

```cpp
#include <iostream>
#include "ExampleStruct.h"

//Retrieve metadata first
rfk::Struct const& sbase = ExampleStructBase::staticGetArchetype();
rfk::Struct const& s = ExampleStruct::staticGetArchetype();
```

- getNestedStruct / getNestedClass / getNestedEnum: Allows to retrieve any reflected archetype nested inside a struct/class
```cpp
rfk::Struct const* snested = s.getNestedStruct("NestedStruct");
```