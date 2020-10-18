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
#### Method 1 - From the enum type
```cpp
#include "Example.h"

//...

//if the requested enum is not reflected, return nullptr
rfk::Enum const* e = rfk::getEnum<ExampleEnum>();
```

#### Method 2 - From the enum name
```cpp
#include <Refureku/Refureku.h>
//Don't need to include Example.h, however Example.h must be included somewhere in the program

//...

rfk::Enum const* e = rfk::Database::getEnum("ExampleEnum");
```

## Available information
In rfk::Enum, you have access to the following fields (among others):
- id: unique id of this entity
- name: name of the enum
- memorySize: size in bytes of an instance of this enum
- properties: all the simple and complex properties attached to the enum
- underlyingType: the underlying type of the enum
- values: all values contained in the enum

In rfk::EnumValue, you have access to the following fields (among others):
- id: unique id of this entity
- name: name of the enum value
- properties: all the simple and complex properties attached to the enum value
- value: value of the enum value (as int64)

## Available methods
