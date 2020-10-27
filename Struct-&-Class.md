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

### Method 2 - From the struct/class name
```cpp
#include <Refureku/Refureku.h>
//Don't need to include Example.h, however Example.h must be included somewhere in the program

//...

rfk::Struct const* s = rfk::Database::getStruct("ExampleStruct");
rfk::Class const* c = rfk::Database::getClass("ExampleClass");
```

### Method 3 - From an instance of the struct/class
To use this method, your struct/class must inherit directly or indirectly from rfk::ReflectedObject:
```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

struct RFKStruct() ExampleStruct : public rfk::ReflectedObject
{
    ExampleStruct_GENERATED
};

FILE_GENERATED
```

```cpp
//.cpp
#include <iostream>

#include "Example.h"

//...

//Create an instance of ExampleStruct somewhere in the program, and store it in a rfk::ReflectedObject*
rfk::Struct const& s = ExampleStruct::staticGetArchetype();
rfk::ReflectedObject* instance = s.makeInstance<rfk::ReflectedObject>();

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
Head to the [[Fields]] section for rfk::Field rfk::StaticField usage explanation.

### getMethod / getMethods / getStaticMethod / getStaticMethods
Retrieve a reflected method from the struct/class. You can optionally narrow the research with 2nd and 3rd arguments:
```cpp
rfk::StaticMethod const* baseStaticMethod = s.getStaticMethod("baseStaticMethod", rfk::EMethodFlags::Default, true);

//Use the templated version of getMethod / getStaticMethod to select a specific overload
rfk::Method const* method1 = s.getMethod<void(int)>("method");
rfk::Method const* method2 = s.getMethod<void(int) const>("method");
rfk::Method const* method3 = s.getMethod<void(float)>("method");
```
Head to the [[Methods]] section for rfk::Method and rfk::StaticMethod usage explanation.

### makeInstance
Create an instance of the struct/class:
```cpp
void* instance = s.makeInstance(); //Store an ExampleStruct* in a void*
ExampleStructBase* instance2 = s.makeInstance<ExampleStructBase>(); //Store an ExampleStruct in a ExampleStructBase*

//Must delete instances manually
delete instance;
delete instance2;
```

You can also call makeInstance with parameters if you have a corresponding [CustomInstantiator](https://github.com/jsoysouvanh/Refureku/wiki/Properties#custominstantiator-method) method in your struct/class.

### isBaseOf / inherhitsFrom
Check whether a struct/class is the base class of or inherits from another struct/class.
```cpp
s.isBaseOf(sbase); //false
s.isBaseOf(s); //true
s.inheritsFrom(sbase); //true
s.inheritsFrom(s); //false
```

## Create and register metadata for a non-reflected struct/class
This could be useful when you want to reflect types from third-party libraries for example. One drawback however is that you won't be able to reflect fields or private stuff. It is theoretically possible to reflect fields manually, but it would mean rewriting the whole generated code manually, which is not realistic.  
To reflect an existing class with methods, just inherit and/or wrap the class, like in the following example:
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