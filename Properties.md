Properties are additional data that can be attached to any entity through the reflection macro. [Some properties are native](https://github.com/jsoysouvanh/Refureku/wiki/Builtin-Properties) to Refureku and can be used right away, but it is also possible to [create new properties](https://github.com/jsoysouvanh/Refureku/wiki/Custom-Properties) very easily. Properties can also [generate user-defined code](https://github.com/jsoysouvanh/Refureku/wiki/Generate-property-specific-code) in files using them.

### Retrieve properties from an entity

Consider the following header file:
```cpp
//ExampleClass.h
#pragma once

#include <Refureku/NativeProperties.h>

#include "Generated/ExampleClass.rfk.h"

class RFKClass(ParseAllNested) ExampleClass
{
    ExampleClass_GENERATED
};

File_GENERATED
```

```cpp
#include "ExampleClass.h"

//...

rfk::Class const& classArchetype = ExampleClass::staticGetArchetype();

//Retrieve ParseAllNested by static type
ParseAllNested const* prop1 = classArchetype.getProperty<ParseAllNested>();

//Retrieve a property by predicate
//This retrieves the first property having an int field named i
rfk::Property const* prop2 = classArchetype.getProperty([](rfk::Property const* p)
  {
    rfk::Field const* f = p->getArchetype().getField("i");
    return f != nullptr && f->type == rfk::Type::getType<int>();
  });