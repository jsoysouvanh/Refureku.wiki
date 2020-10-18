## Reflect methods

```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

class RFKClass() ExampleClass
{
    private:
        RFKMethod()
        static void staticMethod() {}

    public:
        RFKMethod()
        int method(int i)
        {
            std::cout << "int method(int i)" << std::endl;
            return i;
        }

        RFKMethod()        
        int method(int i) const
        {
            std::cout << "int method(int i) const" << std::endl;
            return i;
        }

        RFKMethod()
        int method(float f)
        {
            std::cout << "int method(float f)" << std::endl;
            return (int)f;
        }

    ExampleClass_GENERATED
};

File_GENERATED
```

## Retrieve methods metadata
This is explained in [this section](https://github.com/jsoysouvanh/Refureku/wiki/Structs-&-Classes#getmethod--getmethods--getstaticmethod--getstaticmethods).

## Available information
in rfk::Method and rfk::StaticMethod, you have access to the following fields (among others):
- id: unique id of this entity
- name: name of the method
- properties: all simple and complex properties attached to the method
- returnType: info on the type returned by the method
- parameters: info on the parameters of the method (name and type)

## Available methods
```cpp
#include <Refureku/Refureku.h>
#include "Example.h"

//...

rfk::Class const& c = ExampleClass::staticGetArchetype();

rfk::StaticMethod const* staticMethod = c.getStaticMethod("staticMethod");

rfk::Method const* method1 = c.getMethod<int(int)>("method");
rfk::Method const* method2 = c.getMethod<int(int) const>("method");
rfk::Method const* method3 = c.getMethod<int(float)>("method");
```

### invoke / checkedInvoke / rInvoke / checkedRInvoke
Those 4 methods work exactly like [rfk::Function::invoke](https://github.com/jsoysouvanh/Refureku/wiki/Functions#invoke), [rfk::Function::checkedInvoke](https://github.com/jsoysouvanh/Refureku/wiki/Functions#checkedinvoke), [rfk::Function::rInvoke](https://github.com/jsoysouvanh/Refureku/wiki/Functions#rinvoke) and [rfk::Function::checkedRInvoke](https://github.com/jsoysouvanh/Refureku/wiki/Functions#checkedrinvoke) respectively.  
The only difference is that rfk::Method needs an instance of the class to call the method.

```cpp
staticMethod->invoke();

ExampleClass instance;

method1->checkedInvoke(&instance, 1);
method2->rInvoke<int>(&instance, 2);
method3->checkedRInvoke<int>(&instance, 3.0f);
```

### isConst
### isFinal
### isInline
### isOverride
### isPureVirtual
### isStatic
### isVirtual