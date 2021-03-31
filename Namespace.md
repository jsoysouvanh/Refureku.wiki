## Reflect namespaces

```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

namespace ExampleNamespace RFKNamespace()
{
    namespace NestedNamespace RFKNamespace()
    {
    }
}

File_GENERATED
```

C++17 nested namespace declaration is also supported, but note that all namespaces will be assigned the same properties:

```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

namespace ExampleNamespace::NestedNamespace RFKNamespace()
{
}

File_GENERATED
```

Note that declaring the same namespace multiple times in a single file will produce an error. Declaring the same namespaces in different files is however valid.

```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

namespace ExampleNamespace RFKNamespace()
{
    //Do something
}

/*
// ---------v This produces an error
namespace ExampleNamespace RFKNamespace()
{
    //Do something else
}

// ---------v This also produces an error because ExampleNamespace is already defined above
namespace ExampleNamespace::NestedNamespace RFKNamespace()
{
    //Do something
}
*/

File_GENERATED
```

## Retrieve namespace metadata

### Method 1 - From the namespace id
```cpp
#include <Refureku/Refureku.h>

//...
uint64_t namespaceId = 42u;
rfk::Namespace const* f = rfk::Database::getNamespace(namespaceId);
```

### Method 2 - From the namespace name
```cpp
#include <Refureku/Refureku.h>

//...

rfk::Namespace const* n = rfk::Database::getNamespace("ExampleNamespace");

//Can chain :: to find a nested namespace in a single call
rfk::Namespace const* n2 = rfk::Database::getNamespace("ExampleNamespace::NestedNamespace");
```

## Available information
In rfk::Namespace, you have access to the following fields (among others):
- all [rfk::Entity fields](https://github.com/jsoysouvanh/Refureku/wiki/Entity#available-information)
- namespaces: collection containing all namespaces nested in the namespace
- archetypes: collection containing all structs, classes and enums nested in the namespace
- variables: collection containing all variables nested in the namespace
- functions: collection containing all functions nested in the namespace

## Available methods
```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

namespace ExampleNamespace RFKNamespace()
{
    namespace NestedNamespace RFKNamespace() {}

    RFKVariable()
    inline int i = 0;

    RFKFunction()
    inline void freeFunction() {}

    struct RFKStruct() ExampleStruct { ExampleStruct_GENERATED };
    class RFKClass() ExampleClass { ExampleClass_GENERATED };
    enum class RFKEnum() ExampleEnum {};
}

File_GENERATED
```
```cpp
#include <Refureku/Refureku.h>

//...

rfk::Namespace const* n = rfk::Database::getNamespace("ExampleNamespace");
```

### getNamespace
Retrieve a reflected namespace nested inside the namespace.
```cpp
rfk::Namespace const* nestedNamespace = n->getNamespace("NestedNamespace");
```

### getVariable
Retrieve a reflected variable nested inside the namespace. You can optionally narrow the research with 2nd and 3rd arguments:
```cpp
rfk::Variable const* v = n->getVariable("i");
```

### getFunction
Retrieve a reflected function nested inside the namespace. You can optionally narrow the research with 2nd and 3rd arguments:
```cpp
rfk::Function const* f = n->getFunction("freeFunction");
```

### getStruct
Retrieve a reflected struct nested inside the namespace.
```cpp
rfk::Struct const* s = n->getStruct("ExampleStruct");
```

### getClass
Retrieve a reflected class nested inside the namespace.
```cpp
rfk::Class const* c = n->getClass("ExampleClass");
```

### getEnum
Retrieve a reflected enum nested inside the namespace.
```cpp
rfk::Enum const* e = n->getEnum("ExampleEnum");
```