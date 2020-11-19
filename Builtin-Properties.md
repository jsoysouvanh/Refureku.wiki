
- [ParseAllNested](https://github.com/jsoysouvanh/Kodgen#parseallnested-namespace--struct--class)
- [CustomInstantiator](#custominstantiator-method)

### CustomInstantiator (Method)
CustomInstantiator is used to provide custom ways of instantiating a struct or class through the rfk::Struct::makeInstance method. By default, we can only call this method without parameters (it will call the default constructor if it is not deleted, otherwise the method will return nullptr). Using the CustomInstantiator property, we can write the following:

```cpp
#pragma once

#include <iostream>

#include "Generated/ExampleClass.rfk.h"

class RFKClass() ExampleClass
{
    protected:
        RFKMethod(CustomInstantiator)
        static ExampleClass* customInstantiateMethod(int i, float f)
        {
            std::cout << "Use customInstantiateMethod(int i, float f)" << std::endl;

            return new ExampleClass(i, f);
        }

    public:
        ExampleClass() = delete;
        ExampleClass(int i, float f) {  }

    ExampleClass_GENERATED
};

File_GENERATED
```

```cpp
#include "ExampleClass.h"

//...

rfk::Class const& c = ExampleClass::staticGetArchetype();

/**
*    Return nullptr because ExampleClass is not default constructible.
*    However, if we define a CustomInstantiator tagged method which takes no argument,
*    it will be used.
*/
ExampleClass* instance1 = c.makeInstance<ExampleClass>();

//ExampleClass will be instantiated through customInstantiateMethod
ExampleClass* instance2 = c.makeInstance<ExampleClass>(42, 3.14f);

delete instance1;
delete instance2;
```

A CustomInstantiator tagged method **MUST** be static and return a pointer to the outer class. If the method doesn't fulfill those requirements, the compilation will fail with an explicit error message.

Using the CustomInstantiator property on a parameterless method will override the default instantiator of the class.