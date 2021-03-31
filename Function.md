## Reflect non-member functions

```cpp
//Example.h
#pragma once

#include <iostream>

#include "Generated/Example.rfk.h"

RFKFunction()
inline int freeFunction(int i)
{
    std::cout << "int freeFunction(" << i << ")" << std::endl;
    return i;
}

File_GENERATED
```

## Retrieve functions metadata

### Method 1 - From the function id
```cpp
#include <Refureku/Refureku.h>

//...
uint64_t funcId = 42u;
rfk::Function const* f = rfk::Database::getFunction(funcId);
```

### Method 2 - From the function name
```cpp
#include <Refureku/Refureku.h>
//Don't need to include Example.h but it must be included in at least one source file

//...

rfk::Function const* f = rfk::Database::getFunction("freeFunction");
```

## Available information
In rfk::Function, you have access to the following fields (among others):
- all [rfk::Entity fields](https://github.com/jsoysouvanh/Refureku/wiki/Entity#available-information)
- returnType: info on the type returned by the function
- parameters: info on the parameters of the function (name and type)

> **Note:** returnType and parameters.type work well only when they are reflected types. The archetype field contained in the type will be nullptr when used with non-reflected types.

## Available methods
```cpp
//Example.h
#pragma once

#include <iostream>
#include <string>

#include "Generated/Example.rfk.h"

RFKFunction()
inline int freeFunction(std::string s)
{
    std::cout << "int freeFunction(" << s << ")" << std::endl;
    return 0;
}

File_GENERATED
```

```cpp
#include <Refureku/Refureku.h>

//...

rfk::Function const* f = rfk::Database::getFunction("freeFunction");
```

### invoke
Invoke the function with the provided arguments, and discard the return value if there is any.  
**In debug mode**, invoke checks that you feed the correct number of arguments to the function call (parameter type is not checked). If the number of passed parameter is incorrect, a rfk::ArgCountMismatch exception is thrown.  
**In release mode**, invoke won't check anything (expect a crash or potential unexpected behavior when used with bad arguments).
```cpp
try
{
    //In this case, template deduction deduces "example" as a const char (&)[8]
    //so the underlying function will be called with a const char (&)[8]... which leads to a crash
    //Make sure to specify the template type when template deduction fails, no implicit conversion is made.
    //f->invoke("example");

    f->invoke<std::string>("example"); //"example" is correctly passed as a string
    
    f->invoke<std::string>("example", 1); //throw ArgCountMismatch in debug mode
}
catch (rfk::ArgCountMismatch const& e)
{
    std::cout << e.what() << std::endl;
}
```

### checkedInvoke
Invoke the function with the provided arguments, and discard the return value if there is any.  
The only difference with invoke is that argument count AND types are checked (type checking correctly works when called with reflected types), both in debug and release mode.
```cpp
try
{
    f->checkedInvoke<std::string>("try"); //correct call
    f->checkedInvoke("try", 1); //throw ArgCountMismatch
    f->checkedInvoke("try"); //throw ArgTypeMismatch because "try" is deduced as const char(&)[4]
}
catch (rfk::ArgCountMismatch const& e)
{
    std::cout << e.what() << std::endl;
}
catch (rfk::ArgTypeMismatch const& e)
{
    std::cout << e.what() << std::endl;
}
```

### rInvoke
Invoke the function with the provided arguments, and retrieve the return value.  
The same checks as the [invoke method](#invoke) are performed.
```cpp
try
{
    //In this case, template deduction deduces "example" as a const char (&)[8]
    //so the underlying function will be called with a const char (&)[8]... which leads to a crash
    //Make sure to specify the template type when template deduction fails, no implicit conversion is made.
    //f->rInvoke<int>("example");

    f->rInvoke<int, std::string>("example"); //0

    f->rInvoke<int, std::string>("example", 1); //throw ArgCountMismatch in debug mode
}
catch (rfk::ArgCountMismatch const& e)
{
    std::cout << e.what() << std::endl;
}
```

### checkedRInvoke
Invoke the function with the provided arguments, and retrieve the return value.  
The same checks as the [checkedInvoke method](#checkedinvoke) are performed.
```cpp
try
{
    f->checkedRInvoke<int, std::string>("try"); //correct call, return 0
    f->checkedRInvoke<int>("try", 1); //throw ArgCountMismatch
    f->checkedRInvoke<int>("try"); //throw ArgTypeMismatch because "try" is deduced as const char(&)[4]
}
catch (rfk::ArgCountMismatch const& e)
{
    std::cout << e.what() << std::endl;
}
catch (rfk::ArgTypeMismatch const& e)
{
    std::cout << e.what() << std::endl;
}
```