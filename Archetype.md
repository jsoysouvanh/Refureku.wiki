## Retrieve an archetype metadata
### Method 1 - You know the concrete type of the archetype
This function requires the queried type **to be complete**, so it won't work on forward declared types even if they are reflected in another file.
```cpp
#include <Refureku/Refureku.h>

//...

rfk::Archetype const* archetype = rfk::getArchetype</* the type you want */>();
```

### Method 2 - You know the type name and the kind of archetype
- if you are looking for a Struct or a Class, refer to [this section](https://github.com/jsoysouvanh/Refureku/wiki/Struct-&-Class#retrieve-structsclasses-metadata);
- if you are looking for an Enum, refer to [this section](https://github.com/jsoysouvanh/Refureku/wiki/Enum-&-EnumValue#retrieve-enums-and-enum-values-metadata);

### Method 3 - You only know the type name
This method has a heavier cost compared to the 2 previous methods, so use it only if you can't use other methods:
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

## Create an archetype for a non-reflected struct, class or enum
This could be useful when you want to reflect types from third party libraries for example.

### Method 1 - You don't need to reflect fields
This is the most straightforward way to proceed, but it implies you will not be able to reflect fields, nor private stuff.  
Just inherit and/or wrap the class you want to reflect, like in the following example:
```cpp
//String.h
#pragma once

#include <string>
/* #include <Refureku/Object.h> */

#include "Generated/String.rfk.h"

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

You now can use String instead of std::string in your code, and have access to reflected methods.