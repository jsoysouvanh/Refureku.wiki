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
#include <iostream>
#include <Refureku/Refureku.h>

//...

rfk::Function const* inlineFunc = rfk::Database::getFunction("inlineFunction");

//If you want to get the result of the call, use rInvoke
std::cout << inlineFunc->rInvoke<int>(42) << std::endl; //prints 42

//If you don't care about the result, just call the function with invoke
inlineFunc->invoke(42);

//Get a function inside a namespace
rfk::Function const* namespaceFunc = rfk::Database::getNamespace("ExampleNamespace")->getFunction("functionInsideNamespace");
```

Get a function from a name and return/parameters type:

```cpp
rfk::Function const* f = rfk::Database::getFunction<int(int)>("inlineFunction");
```

> **Note:** This only works properly when all provided template types (return type as well as argument types) are reflected types. All non-reflected types are considered the same, so you might not get the expected result when used with non-reflected types.

