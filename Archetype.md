## Retrieve an archetype metadata
### Method 1 - From the archetype type
This function requires the queried type **to be complete**, so it won't work on forward declared types even if they are reflected in another file.
```cpp
#include <Refureku/Refureku.h>

//...

rfk::Archetype const* archetype = rfk::getArchetype</* the type you want */>();
```

### Method 2 - From the archetype id
```cpp
#include <Refureku/Refureku.h>

//...
uint64_t archetypeId = 42u;
rfk::Archetype const* archetype = rfk::Database::getArchetype(archetypeId);
```

### Method 3 - From the archetype name and kind
- if you are looking for a Struct or a Class, refer to [this section](https://github.com/jsoysouvanh/Refureku/wiki/Struct-&-Class#retrieve-structsclasses-metadata);
- if you are looking for an Enum, refer to [this section](https://github.com/jsoysouvanh/Refureku/wiki/Enum-&-EnumValue#retrieve-enums-and-enum-values-metadata);

### Method 4 - From the archetype name
This method has a heavier performance cost compared to the 2 previous methods:
```cpp
#include <Refureku/Refureku.h>

//...

rfk::Archetype const* archetype = rfk::Database::getArchetype("ArchetypeName");
//Use archetype->kind or rfk::entityCast for more info
```

## Available information
In rfk::Archetype, you have access to the following fields (among others):
- all [rfk::Entity fields](https://github.com/jsoysouvanh/Refureku/wiki/Entity#available-information)
- accessSpecifier: access specifier of this archetype (relevant only when the archetype is nested in another struct or class)
- memorySize: size in bytes of an instance of this archetype