The database class is a singleton referencing the metadata of all reflected entities in the program. It is the API entry point to search for entities by name or id.  
One can get the database instance by writing:

```cpp
#include <Refureku/Refureku.h>

rfk::Database const& database = rfk::getDatabase();
```

Check the [Database documentation](https://jsoysouvanh.github.io/Refureku/classrfk_1_1_database.html) for more information.