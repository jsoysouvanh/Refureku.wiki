Once you've setup the generator as explained in [this part](https://github.com/jsoysouvanh/Refureku/#getting-started), metadata will be generated for the macroed entities contained in included files.
To integrate those reflection metadata to your program, you'll have to follow a few steps:
1. Include the generated file to your header file. For example, if your file is called "Example.h", you'll have to include "Example.rfk.h" (generated file extension and location are customizable). This include **MUST** be the last included file before you write your reflected entity.

```cpp
//Example.h
#pragma once

#include <string>

#include "AnotherExample.h"

//The Generated folder depends on the FileGenerator::settings.outputDirectory setting
//The ".rfk.h" extension depends on the FileGenerator::settings.generatedFilesExtension setting
#include "Generated/Example.rfk.h"
```

2. Add the reflection macro to any entity you want to reflect.
```cpp
enum class RFKEnum() ExampleEnum
{
};
```
Some settings also allow to reflect entities without having to bother with these macros. If you set the **FileParserFactory::parsingSettings.shouldParseAllEntities** setting to true, all entities contained in parsed files will be reflected whether they have the macro or not. See also the [ParseAllNested property](https://github.com/jsoysouvanh/Kodgen#parseallnested-namespace--struct--class).

3. 　Write **File_GENERATED** at the end of your file. This macro wraps all reflection registration boilerplate so that the user do not have to care about it.

A typical header file would look like:

```cpp
//Example.h
#pragma once

//Some includes
//...

#include "Generated/Example.rfk.h" //This is the last include before writing reflected entities

//Some code with reflected entities

File_GENERATED
```