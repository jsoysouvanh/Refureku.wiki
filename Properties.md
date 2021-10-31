Properties are classes that can be attached to any entity through the reflection macro. [Some properties are native](Native-properties) to Refureku, but it is also possible to [create new properties](Create-custom-properties) very easily. Thanks to Kodgen, properties can also be used to [generate custom code](#TODO).

## Attach a property to an entity
Just like any other class, one must include the file declaring the property before using it.

```cpp
#include "ExampleProperty.h"

enum class ENUM(ExampleProperty) ExampleEnum {};
```

Here, a default-constructed instance of ExampleProperty is attached to the ExampleEnum entity.  
You can of course use a non-default constructor as well:

```cpp
enum class ENUM(ExampleProperty("Jan", "Ken", "Pon")) ExampleEnum {};
```

> **Note**: You don't need to add {} or () when default-constructing a property.

## Retrieve properties from an entity
The rfk::Entity class contains a few methods to retrieve properties, by name, static type, predicate or index. Check the [entity documentation](https://jsoysouvanh.github.io/Refureku/classrfk_1_1_entity.html) for details.

```cpp
rfk::Entity const* entity = rfk::getDatabase().getFileLevelEnumByName("ExampleEnum");

if (rfk::ExampleProperty const* p = entity->getProperty<ExampleProperty>())
{
    //Use p
}
```