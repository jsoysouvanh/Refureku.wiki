
Namespaces can be reflected like this:

```cpp
#pragma once

#include "Generated/ExampleNamespace.rfk.h"

namespace ExampleNamespace RFKNamespace()
{
    namespace ExampleNamespaceNested RFKNamespace()
    {
    }
}

File_GENERATED
```

C++17 nested namespace declaration is also supported, but note that all namespaces will be assigned the same properties:

```cpp
#pragma once

#include "Generated/ExampleNamespace.rfk.h"

namespace ExampleNamespace::ExampleNamespaceNested RFKNamespace()
{
}

File_GENERATED
```

Note that declaring the same namespace multiple times in a single file will produce an error. Declaring the same namespaces in different files is however valid.

```cpp
#pragma once

#include "Generated/ExampleNamespace.rfk.h"

namespace ExampleNamespace RFKNamespace()
{
    //Do something
}

// ---------v This produces an error
namespace ExampleNamespace RFKNamespace()
{
    //Do something else
}

// ---------v This also produces an error because ExampleNamespace is already defined above
namespace ExampleNamespace::ExampleNamespaceNested RFKNamespace()
{
    //Do something
}

File_GENERATED
```

Use namespace reflected data:

```cpp
#include <Refureku/TypeInfo/Database.h>

//...

rfk::Namespace const* en = rfk::Database::getNamespace("ExampleNamespace");
rfk::Namespace const* enn = rfk::Database::getNamespace("ExampleNamespace::ExampleNamespaceNested");

rfk::Struct const* s = en->getStruct("SomeReflectedStruct");
rfk::Class const* c = en->getClass("SomeReflectedClass");
rfk::Enum const* e = en->getEnum("SomeReflectedEnum");
rfk::Namespace const* nn = en->getNestedNamespace("ExampleNamespaceNested");
```
