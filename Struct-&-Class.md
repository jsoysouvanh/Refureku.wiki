The Class and Struct classes inherit from Archetype and contain additional data such as fields and methods. Class and Struct are not different from each other in the current library implementation but are still separated to allow further development.

## Reflect classes and structs
```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

struct RFKStruct() ExampleStruct
{
    //Struct content goes here

    ExampleStruct_GENERATED
};

class RFKClass() ExampleClass
{
    //Class content goes here

    ExampleClass_GENERATED
};

File_GENERATED
```
> **Note:** Don't forget to write [ClassName]_GENERATED at the very end of your class/struct to inject generated code!   

> **Note 2:** The reflection macro names can be changed by modifying the FileParserFactory::parsingSettings.propertyParsingSettings.structMacroName and classMacroName settings.

## Retrieve structs/classes metadata

### Method 1 - From the concrete struct/class type
```cpp
#include "Example.h"

//...

rfk::Struct const& s = ExampleStruct::staticGetArchetype();
rfk::Class const& c = ExampleClass::staticGetArchetype();
```

### Method 2 - From the struct/class id
```cpp
#include <Refureku/Refureku.h>

//...
uint64_t structId = 42u;
uint64_t classId = 43u;

rfk::Struct const* s = rfk::Database::getStruct(structId);
rfk::Class const* c = rfk::Database::getClass(classId);
```

### Method 3 - From the struct/class name
```cpp
#include <Refureku/Refureku.h>
//Don't need to include Example.h, however Example.h must be included somewhere in the program

//...

rfk::Struct const* s = rfk::Database::getStruct("ExampleStruct");
rfk::Class const* c = rfk::Database::getClass("ExampleClass");
```

### Method 4 - From an instance of the struct/class
To use this method, your struct/class must inherit directly or indirectly from rfk::Object:
```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

struct RFKStruct() ExampleStruct : public rfk::Object
{
    //Struct content goes here

    ExampleStruct_GENERATED
};

FILE_GENERATED
```

```cpp
//.cpp
#include <iostream>

#include "Example.h"

//...

//Create an instance of ExampleStruct somewhere in the program, and store it in a rfk::Object*
rfk::Struct const& s = ExampleStruct::staticGetArchetype();
rfk::Object* instance = s.makeInstance<rfk::Object>();

//...

//Get the metadata of the object through getArchetype()
rfk::Struct const& s2 = instance->getArchetype();

std::cout << std::boolalpha << (&s == &s2) << std::endl; //true

delete instance;
```

## Available information
In rfk::Struct and rfk::Class, you have access to the following fields (among others):
- all [rfk::Archetype fields](https://github.com/jsoysouvanh/Refureku/wiki/Archetype#available-information)
- directParents: all reflected types this struct/class directly inherits from
- children: all structs/classes which inherit directly or indirectly from this struct/class
- fields: all fields contained in this struct/class, including inherited fields (even private ones)
- staticFields: all static fields contained in this struct/class, including inherited static fields (even private ones)
- methods: all methods declared in this struct/class
- staticMethods: all static methods declared in this struct/class

## Available methods

Consider this header file:
```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

struct RFKStruct() ExampleStructBase
{
    protected:
        RFKField()
        int baseField;

    public:
        RFKMethod()
        static void baseStaticMethod() {}

    ExampleStructBase_GENERATED
};

struct RFKStruct() ExampleStruct : public ExampleStructBase
{
    private:
        RFKField()
        static ExampleStructBase* staticField;

    protected:
        struct RFKStruct() NestedStruct
        {
            NestedStruct_GENERATED
        };

        RFKMethod()
        void method(int i) {}
        
        RFKMethod()        
        void method(int i) const {}

        RFKMethod()
        void method(float f) {}

    ExampleStruct_GENERATED
};

FILE_GENERATED
```

```cpp
#include <iostream>
#include "Example.h"

//Retrieve metadata first
rfk::Struct const& sbase = ExampleStructBase::staticGetArchetype();
rfk::Struct const& s = ExampleStruct::staticGetArchetype();
```

### getNestedStruct / getNestedClass / getNestedEnum
Retrieve any reflected archetype nested inside a reflected struct/class. You can optionaly specify a specific access specifier:
```cpp
rfk::Struct const* snested = s.getNestedStruct("NestedStruct", rfk::EAccessSpecifier::Protected);
```

### getField / getFields / getStaticField / getStaticFields
Retrieve a reflected field from the struct/class. You can optionally narrow the research with 2nd and 3rd arguments:
```cpp
rfk::Field const* baseField = s.getField("baseField", rfk::EFieldFlags::Protected, true); //3rd argument -> consider inherited fields
rfk::StaticField const* staticField = s.getStaticField("staticField"); //default value for 2nd argument matches everything
```
Head to the [[Field]] section for rfk::Field rfk::StaticField usage explanation.

### getMethod / getMethods / getStaticMethod / getStaticMethods
Retrieve a reflected method from the struct/class. You can optionally narrow the research with 2nd and 3rd arguments:
```cpp
rfk::StaticMethod const* baseStaticMethod = s.getStaticMethod("baseStaticMethod", rfk::EMethodFlags::Default, true);

//Use the templated version of getMethod / getStaticMethod to select a specific overload
rfk::Method const* method1 = s.getMethod<void(int)>("method");
rfk::Method const* method2 = s.getMethod<void(int) const>("method");
rfk::Method const* method3 = s.getMethod<void(float)>("method");
```
Head to the [[Method]] section for rfk::Method and rfk::StaticMethod usage explanation.

### makeInstance
Create an instance of the struct/class:
```cpp
void* instance = s.makeInstance(); //Store an ExampleStruct* in a void*
ExampleStructBase* instance2 = s.makeInstance<ExampleStructBase>(); //Store an ExampleStruct in a ExampleStructBase*

//Must delete instances manually
delete instance;
delete instance2;
```

You can also call makeInstance with parameters if you have a corresponding [CustomInstantiator](https://github.com/jsoysouvanh/Refureku/wiki/Builtin-Properties#custominstantiator-method) method in your struct/class.

### isBaseOf / isSubclassOf
Check whether a struct/class is a base class or subclass of another struct/class.
```cpp
s.isBaseOf(sbase); //false
s.isBaseOf(s); //true
s.isSubclassOf(sbase); //true
s.isSubclassOf(s); //false
```

## Create and register metadata for a non-reflected struct/class
This could be useful when you want to reflect types from third-party libraries for example.

### Method 1
Just inherit and/or wrap the class, like in the following example. 
A major drawback, however, is that fields and methods you don't have access to can't be reflected.
```cpp
//CustomString.h
#pragma once

#include <string>
/* #include <Refureku/Object.h> */

#include "Generated/CustomString.rfk.h"

// You can even inherit from rfk::Object to have access to the virtual getArchetype method
class RFKClass() String : protected std::string /*, public rfk::Object */
{
    public:
        //Use parent class constructors
        using std::string::string;

        RFKMethod()
        inline size_t Size() const noexcept { return std::string::size(); }

        //...

    String_GENERATED
};

File_GENERATED
```

Now you can use String instead of std::string in your code, and have access to reflected methods.

### Method 2
Write the registration code manually.
One drawback however is that you won't be able to reflect members you can't access (protected/private members mostly).

```cpp
//Vector3.h
#pragma once

#include <type_traits>

#include <Refureku/TypeInfo/Archetypes/Class.h>
#include <Refureku/TypeInfo/Archetypes/GetArchetype.h> //To specialize rfk::getArchetype

namespace some_namespace
{
    template <typename T>
    class Vector3
    {
        static_assert(std::is_arithmetic_v<T>, "Can't make vectors with non-arithmetic types.");

        public:
            static inline T exampleStaticField;

            T x;
            T y;
            T z;

            static inline float dot(Vector3 const& lhs, Vector3 const& rhs)
            {
                return lhs.x * rhs.x + lhs.y * rhs.y + lhs.z * rhs.z;
            }

            inline float sqrSize() const noexcept
            {
                return x * x + y * y + z * z;
            }
    };
}

using Vector3f = some_namespace::Vector3<float>;

//The specialization must be inside the rfk namespace
namespace rfk
{
    template <>
    Archetype const* getArchetype<Vector3f>() noexcept;
}
```

```cpp
//Vector3.cpp
#include "Vector3.h"

#include <Refureku/TypeInfo/Archetypes/ArchetypeRegisterer.h>

//Optionally include the properties used for the registration
#include "CustomProperties.h"

std::hash<std::string> stringHasher;

template <>
rfk::Archetype const* rfk::getArchetype<Vector3f>() noexcept
{
    static bool initialized = false;
    static rfk::Class type("Vector3f", stringHasher("some_namespace::Vector3<float>"), sizeof(Vector3f));

    if (!initialized)
    {
        initialized = true;

        //Add properties to the class
        static CustomProperty vector3fProp(2, 3);
        type.addProperty(&vector3fProp);

        //Register fields
        rfk::Field* field;
        field = type.addField("x", stringHasher("some_namespace::Vector3<float>::x"), rfk::Type::getType<float>(), rfk::EFieldFlags::Public, &type, offsetof(Vector3f, x));
        field = type.addField("y", stringHasher("some_namespace::Vector3<float>::y"), rfk::Type::getType<float>(), rfk::EFieldFlags::Public, &type, offsetof(Vector3f, y));
        field = type.addField("z", stringHasher("some_namespace::Vector3<float>::z"), rfk::Type::getType<float>(), rfk::EFieldFlags::Public, &type, offsetof(Vector3f, z));

        //Optionally add properties to the fields
        static CustomProperty fieldProp(1, 2);
        field->addProperty(&fieldProp);

        //Register static fields
        rfk::StaticField* staticField = type.addStaticField("exampleStaticField", stringHasher("some_namespace::Vector3<float>::exampleStaticField"), rfk::Type::getType<float>(), rfk::EFieldFlags::Public | rfk::EFieldFlags::Static, &type, &some_namespace::Vector3<float>::exampleStaticField);

        //Register methods
        rfk::Method* method = type.addMethod("sqrSize", stringHasher("some_namespace::Vector3<float>::sqrSize()"), rfk::Type::getType<float>(),
                std::make_unique<rfk::MemberFunction<Vector3f, float()>>(static_cast<float(Vector3f::*)() const noexcept>(&Vector3f::sqrSize)),
                rfk::EMethodFlags::Public | rfk::EMethodFlags::Inline | rfk::EMethodFlags::Const);

        //Register static methods
        rfk::StaticMethod* staticMethod = type.addStaticMethod("dot", stringHasher("some_namespace::Vector3<float>::dot(Vector3 const&, Vector3 const&)"), rfk::Type::getType<float>(),
                std::make_unique<rfk::NonMemberFunction<float(Vector3f const&, Vector3f const&)>>(static_cast<float(*)(Vector3f const&, Vector3f const&)>(&Vector3f::dot)),
                rfk::EMethodFlags::Public | rfk::EMethodFlags::Static | rfk::EMethodFlags::Inline);

        staticMethod->parameters.reserve(2);
        staticMethod->addParameter("lhs", rfk::Type::getType<Vector3f const&>())->addParameter("rhs", rfk::Type::getType<Vector3f const&>());
    }

    return &type;
}

//Register the class to the database (note that it is not registered in any namespace)
rfk::ArchetypeRegisterer vector3fRegisterer = rfk::getArchetype<Vector3f>();
```