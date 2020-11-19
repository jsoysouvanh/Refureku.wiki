
- [ParseAllNested](https://github.com/jsoysouvanh/Kodgen#parseallnested-namespace--struct--class)
- [CustomInstantiator](#custominstantiator-method)
- [PropertySettings](#propertysettings-property)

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

### PropertySettings (Property)
PropertySettings allows to define how a property should be used. It can only be attached to a property declaration (struct or class), inheriting from rfk::Property. It takes 3 parameters (the 2nd and 3rd ones being optional):
1. targetEntityKind: The kind of entities the property can be attached to. Use the | operator to make a mask of all entities the property can be attached to.
2. allowMultiple: Is this property allowed to be attached multiple times to the same entity?
3. shouldInherit: This argument is only relevant if targetEntityKind contains at least one of Struct, Class and Method. When set to true, this property will be inherited by structs/classes inheriting from any struct/class using this property. It works the same for methods override.  

Let's clarify with a concrete example:

```cpp
//ExampleProperty.h
#pragma once

#include <Refureku/TypeInfo/Properties/PropertySettings.h>

#include "Generated/ExampleProperty.rfk.h"

struct RFKStruct(PropertySettings(rfk::EEntityKind::Field | rfk::EEntityKind::Class, false, true))
    ExampleProperty : public rfk::Property
{
    ExampleProperty_GENERATED
};
```

```cpp
//Test.h
#pragma once

#include "ExampleProperty.h"

#include "Generated/Test.rfk.h"

//This will generate a compilation error as rfk::EEntityKind::Struct is not part of the targetEntityKind mask for ExampleProperty
struct RFKStruct(ExampleProperty) TestStruct { TestStruct_GENERATED };

//rfk::EEntityKind::Class is part of the targetEntityKind mask, it's fine
class RFKClass(ExampleProperty) TestClass
{
    //This will generated a compilation error as ExampleProperty can be attached maximum once per entity (allowMultiple: false)
    RFKField(ExampleProperty, ExampleProperty)
    int i;

    TestClass_GENERATED
};

//Without having to specify anything explicitly TestClass2 will inherit from ExampleProperty
class RFKClass() TestClass2 : public TestClass
{
    TestClass2_GENERATED
};

//It is still possible to override the property by specifying it in the reflection macro.
//If ExampleProperty::allowMultiple is false, the new declaration will override the inherited one.
//If ExampleProperty::allowMultiple is true, TestClass3 will have both the inherited and the new declaration of ExampleProperty.
class RFKClass(ExampleProperty) TestClass3 : public TestClass
{
    TestClass3_GENERATED
};

File_GENERATED
```

```cpp
//main.cpp
#include "Test.h"

//...

TestClass::staticGetArchetype().getProperty<ExampleProperty>() != nullptr; //true
TestClass2::staticGetArchetype().getProperty<ExampleProperty>() != nullptr; //true, because inherited from TestClass

TestClass3::staticGetArchetype().getProperties<ExampleProperty>().size() == 1;
//true, because overridden the ExampleProperty inherited from TestClass
//If ExampleProperty::allowMultiple was true, the size would have been 2
```