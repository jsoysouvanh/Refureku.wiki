
Just like structs and classes, we can reflect enums. If an enum is reflected, nested enum values will automatically be reflected too, but it is still possible to add [properties](#properties) to them.

```cpp
#pragma once

#include "Generated/ExampleEnum.rfk.h"

enum class RFKEnum() ExampleEnum : int
{
	ExampleValue1 = 0u,
	ExampleValue2 RFKEnumVal() = 42u,
	ExampleValue3
};

File_GENERATED
```

```cpp
#include "ExampleEnum.h"

rfk::Enum const* exampleEnumArchetype = rfk::getEnum<ExampleEnum>();

//Iterate over enum values
for (rfk::EnumValue const& enumValue : exampleEnumArchetype->values)
{
    //Do something
    std::cout << enumValue.name << " = " << enumValue.value << std::endl;
}

//Retrieve an EnumValue from name
exampleEnumArchetype->getEnumValue("ExampleValue1");

//Retrieve an EnumValue from int value
exampleEnumArchetype->getEnumValue(0u);
```

From the database:

```cpp
#include <Refureku/TypeInfo/Database.h>

//...

rfk::Enum const* exampleEnumArchetype = rfk::Database::getEnum("ExampleEnum");
```
