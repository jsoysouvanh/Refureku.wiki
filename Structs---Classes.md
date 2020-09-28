
The Class and Struct classes inherit from Archetype and contain additional data such as fields and methods. Class and Struct are not different from each other in the current library implementation, but are still separated to allow further development.

Consider the following header file, let's say ExampleClass.h:

```cpp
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

To retrieve those classes, we can write the following:

```cpp
#include "ExampleClass.h"

//...

rfk::Struct const& exampleStructArchetype = ExampleStruct::staticGetArchetype();
rfk::Class const& exampleClassArchetype = ExampleClass::staticGetArchetype();

//Iterate over fields
for (rfk::Field const& field : exampleClassArchetype.fields)
    //Do something

//Iterate over methods
for (rfk::Method const& method : exampleClassArchetype.methods)
    //Do something
```

You could also retrieve archetypes from the database using the archetype name like so:

```cpp
#include <Refureku/TypeInfo/Database.h>

rfk::Struct const* exampleStructArchetype = rfk::Database::getStruct("ExampleStruct");
rfk::Class const* exampleClassArchetype = rfk::Database::getClass("ExampleClass");
```
Or even use the getArchetype method on an instance of a reflected archetype having the [DynamicGetArchetype property](#dynamicgetarchetype-struct--class).
