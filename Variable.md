## Reflect non-member variables

```cpp
//Example.h
#include <string>

#pragma once

#include "Generated/Example.rfk.h"

RFKVariable()
static int staticVariable;

RFKVariable()
extern std::string normalVariable;

File_GENERATED
```
```cpp
//Example.cpp
#include "Example.h"

std::string normalVariable = "example";
```

> **Note:** For variables with internal linkage (like static variables), you can't know which translation unit's version will be registered to the database if they are included in different source files.

## Retrieve variables metadata

### Method 1 - From the variable id
```cpp
#include <Refureku/Refureku.h>

//...
uint64_t varId = 42u;
rfk::Variable const* v = rfk::Database::getVariable(varId);
```

### Method 2 - From the variable name
```cpp
#include <Refureku/Refureku.h>

//...

rfk::Variable const* staticVar = rfk::Database::getVariable("staticVariable");
rfk::Variable const* normalVar = rfk::Database::getVariable("normalVariable");
```

## Available information
In rfk::Variable, you have access to the following fields (among others):
- all [rfk::Entity fields](https://github.com/jsoysouvanh/Refureku/wiki/Entity#available-information)
- address: address of the variable in memory
- type: struct containing information about the type of the variable (including its archetype)

## Available methods
```
#include <Refureku/Refureku.h>

//...

rfk::Variable const* staticVar = rfk::Database::getVariable("staticVariable");
rfk::Variable const* normalVar = rfk::Database::getVariable("normalVariable");
```

### getData
Retrieve the data contained in the variable.

- if the provided type is a value type, a copy of the variable is returned:
```cpp
staticVar->getData<int>(); //2
normalVar->getData<std::string>(); //"example"
```

- if the provided type is a lvalue reference, a reference to the variable is returned:
```cpp
staticVar->getData<int>(); //0

staticVar->getData<int&>() = 42;

staticVar->getData<int>(); //42
```

- if the provided type is a rvalue reference, the variable content is moved:
```cpp
std::string moveCtored = normalVar->getData<std::string&&>();

moveCtored; //"example"
normalVar->getData<std::string>(); //"" empty string
```

### setData
Set the value of the variable:

- if the provided type is a value or lvalue reference, the variable is copy-assigned:
```cpp
staticVar->setData(2); //can omit <int> template thanks to template deduction
staticVar->getData<int>(); //2

int i = 42;
staticVar->setData(i);
staticVar->getData<int>(); //42
```

- if the provided type is a rvalue reference, the variable is move-assigned:
```cpp
std::string s = "another example";

normalVar->setData(std::move(s));

normalVar->getData<std::string>(); //"another example"
s; //"" empty string
```

**BE CAREFUL:** If template deduction fails, you might write data to unknown memory:
```cpp
normalVar->setData("aa"); //This is deduced as a const char(&)[3], so it won't even compile

//Do this instead
normalVar->setData<std::string>("aa");
```
```cpp
staticVar->setData(42.0f); //It compiles! but no implicit conversion, so set a float inside an int memory...
staticVar->getData<int>(); //Not 42 (I got 1109917696 on my computer)

//Do this instead
staticVar->setData<int>(42.0f); //Force conversion float -> int
staticVar->getData<int>(); //42
```