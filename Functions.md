Reflect non-member functions:

```cpp
//FunctionExample.h
#pragma once

#include "Generated/FunctionExample.rfk.h"

RFKFunction()
inline int inlineFunction(int i) { return i; }

namespace ExampleNamespace RFKNamespace()
{
    RFKFunction()
    void functionInsideNamespace() { }
}

File_GENERATED
```

We can manipulate those functions with the following code:

```cpp
#include <Refureku/Refureku.h>

//...

rfk::Function const* inlineFunc = rfk::Database::getFunction("inlineFunction");

inlineFunc ->invoke(42);

rfk::Function const* namespaceFunc = rfk::Database::getNamespace("ExampleNamespace")->getFunction("functionInsideNamespace");
```