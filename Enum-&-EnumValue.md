## Reflect enums

When an enum is reflected, its values will automatically be reflected too, but it is still possible to add [properties](#properties) to them.

```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

enum class RFKEnum() ExampleEnum
{
    ExampleValue1 = 0u,
    ExampleValue2 RFKEnumVal() = 42u,
    ExampleValue3
};

File_GENERATED
```

## Retrieve enums and enum values metadata
### Method 1 - From the enum type
```cpp
#include "Example.h"

//...

//if the requested enum is not reflected, return nullptr
rfk::Enum const* e = rfk::getEnum<ExampleEnum>();
```

### Method 2 - From the enum name
```cpp
#include <Refureku/Refureku.h>
//Don't need to include Example.h, however Example.h must be included somewhere in the program

//...

rfk::Enum const* e = rfk::Database::getEnum("ExampleEnum");
```

## Available information
In rfk::Enum, you have access to the following fields (among others):
- all [rfk::Archetype fields](https://github.com/jsoysouvanh/Refureku/wiki/Archetype#available-information)
- underlyingType: the underlying type of the enum
- values: all values contained in the enum

In rfk::EnumValue, you have access to the following fields (among others):
- id: unique id of this entity
- name: name of the enum value
- properties: all the simple and complex properties attached to the enum value
- value: value of the enum value (as int64)

## Available methods
Consider the following header:
```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

enum class RFKEnum() ExampleEnum
{
    ExampleValue1 = 0u,
    ExampleValue2 RFKEnumVal() = 42u,
    ExampleValue3
};

File_GENERATED
```

```cpp
#include "Example.h"

//...

//Retrieve metadata first
rfk::Enum const* e = rfk::getEnum<ExampleEnum>();
```

### Enum::getEnumValue
Retrieve an enum value from the enum.
```cpp
rfk::EnumValue const* ev = e->getEnumValue("ExampleValue1");
rfk::EnumValue const* ev2 = e->getEnumValue(0);

ev->value; //0
ev2->name; //"ExampleValue1"
```

### EnumValue::as
Shortcut to cast an enum value to any integral/enum type.
```cpp
rfk::EnumValue const* ev = e->getEnumValue("ExampleValue1");

switch (ev->as<ExampleEnum>())
{
    //...
}
```

## Create and register metadata for a non-reflected enum
This could be useful if you want to reflect enums from third-party libraries for example.
```cpp
//ThirdPartyEnum.h
#pragma once

enum class ThirdPartyEnum : uint16_t
{
    Value1 = 0,
    Value2 = 2
};
```
```cpp
//ThirdPartyEnumReflection.h
#pragma once

#include <Refureku/Refureku.h>
#include "ThirdPartyEnum.h"

//Note that it must be located in the rfk namespace
namespace rfk
{
    template <>
    inline rfk::Enum const* getEnum<ThirdPartyEnum>() noexcept;
}
```
```cpp
//ThirdPartyEnumReflection.cpp
#include "ThirdPartyEnumReflection.h"

//Register the enum to the database
rfk::ArchetypeRegisterer NonReflectedEnumRegisterer = rfk::getEnum<ThirdPartyEnum>();

template <>
rfk::Enum const* rfk::getEnum<ThirdPartyEnum>() noexcept
{
    static bool      initialized = false;
    static rfk::Enum type("ThirdPartyEnum", std::hash<std::string>()("ThirdPartyEnum"), sizeof(ThirdPartyEnum), rfk::Type::getType<uint16_t>());

    if (!initialized)
    {
        initialized = true;

        //unordered_multiset elements are const to prevent hash modification when modifying an element
        //Modifying the outerEntity doesn't impact the hash so we can safely const_cast and modify it without breaking the container
        const_cast<rfk::EnumValue&>(*type.values.emplace("Value1", std::hash<std::string>()("ThirdPartyEnum@Value1"), 0u).first).outerEntity = &type;
        const_cast<rfk::EnumValue&>(*type.values.emplace("Value2", std::hash<std::string>()("ThirdPartyEnum@Value2"), 2u).first).outerEntity = &type;
    }

    return &type;
}
```

Whenever you want to use the getEnum\<ThirdPartyEnum\>() method, you must include "ThirdPartyEnumReflection.h" instead of "ThirdPartyEnum.h" to have the correct template specialization. If you don't do that, the base implementation will be used and nullptr will be returned.