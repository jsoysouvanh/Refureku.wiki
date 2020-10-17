Reflect non-member variables:

```cpp
//VariableExample.h
#pragma once

#include "Generated/VariableExample.rfk.h"

RFKVariable()
static int staticVariable;

namespace ExampleNamespace RFKNamespace()
{
    RFKVariable()
    float variableInsideReflectedNamespace;
}

File_GENERATED
```

We can manipulate those variables with the following code:

```cpp
#include <Refureku/Refureku.h>

//...

rfk::Variable const* staticVar = rfk::Database::getVariable("staticVariable");

staticVar->getData<int>();

//<int> can be ommited thanks to template deduction
//Template must be specified if template deduction fails
staticVar->setData(32);

rfk::Variable const* namespaceVar = rfk::Database::getNamespace("ExampleNamespace")->getVariable("variableInsideReflectedNamespace");
```

> **Note:** For variables with internal linkage (like static variables), you can't know which translation unit's version will be registered to the database if they are included in different source files.