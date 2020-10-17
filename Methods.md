Reflect methods:

```cpp
#pragma once

#include "Generated/ExampleClass.rfk.h"

class RFKClass() ExampleClass
{
    private:
        RFKMethod()
        static void staticNoReturnNoParam() {}
        
        RFKMethod()
        void noReturnNoParam() {}
        
    protected:
        RFKMethod()
        int returnNoParam() const { return 42; }

        RFKMethod()
        int returnNoParam() { return 43; }

    public:
        RFKMethod()
        int returnWithParams(float a, float b) { return a + b; }

    ExampleClass_GENERATED
};

File_GENERATED
```

We can manipulate methods with the following code:

```cpp
#include "ExampleClass.h"

//...

ExampleClass const instance;
rfk::Class const& classArchetype = ExampleClass::staticGetArchetype();

//Get methods and call them
classArchetype.getMethod("noReturnNoParam")->invoke(&instance);  //Note that we can call non const method on const instance
classArchetype.getMethod("returnWithParams")->rInvoke<int>(&instance, 21.0f, 21.0f);   //Return 42

//returnNoParam method has a non-const and a const overload with the same parameters
//If we want to pick the non-const version, we must use the templated getMethod and specify the non-const prototype
rfk::Method const* f3 = classArchetype.getMethod<int()>("returnNoParam");
f3->invoke(&instance);  //If you don't care about the return value, you can omit the template argument
f3->rInvoke<int>(&instance); //Return 43

//To pick the const version, we can either use the templated version with a const prototype...
classArchetype.getMethod<int() const>("returnNoParam")->rInvoke<int>(&instance);	//Return 42

//... or simply use the EMethodFlags::Const
classArchetype.getMethod("returnNoParam", rfk::EMethodFlags::Const)->rInvoke<int>(&instance);	//Return 42

//It works exactly the same for static methods, but we don't need to provide an instance
rfk::StaticMethod const* sf1 = classArchetype.getStaticMethod("staticNoReturnNoParam");
sf1->invoke();
```