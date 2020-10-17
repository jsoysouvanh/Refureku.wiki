Once you've setup the generator as explained in [this part](https://github.com/jsoysouvanh/Refureku/#getting-started), metadata will be generated for the macroed entities contained in included files.
To integrate those reflection metadata to your program, you'll have to follow a few steps:
1. Include the generated file to your header file. For example, if your file is called "Example.h", you'll have to include "Example.rfk.h" (generated file extension and location are customizable). This include **MUST** be the last included file before you write your reflected entity.

	Example:
	```cpp
	//This file is Example.h
	#pragma once

	#include <string>

	#include "AnotherExample.h"

	//The Generated folder depends on the outputDirectory setting
	//The ".rfk.h" extension depends on the generatedFilesExtension setting
	#include "Generated/Example.rfk.h"
	```
2. Add the reflection macro to any entity you want to reflect. Reflection macros are customizable by modifying the **FileParserFactory::parsingSettings.propertyParsingSettings.[entityType]MacroName** setting. For classes and structs, an additional macro [ClassName]_GENERATED has to be inserted just before closing the struct/class.
	```cpp
	namespace ExampleNamespace RFKNamespace() {}

	class RFKClass() ExampleClass
	{
	    RFKField()
	    int exampleField;

	    RFKMethod()
	    void exampleMethod() {}

        ExampleClass_GENERATED
	};

	struct RFKStruct() ExampleStruct
	{
        ExampleStruct_GENERATED
	};

	enum class RFKEnum() ExampleEnum
	{
	    ExampleValue RFKEnumValue() = 42
	};
	```
	Some settings also allow to reflect entities without having to bother with these macros. If you set the **FileParserFactory::parsingSettings.shouldParseAllEntities** setting to true, all entities contained in parsed files will be reflected whether they have the macro or not. See also the [ParseAllNested property](https://github.com/jsoysouvanh/Kodgen#parseallnested).
3. 　Write **File_GENERATED** at the end of your file. This macro wraps all reflection registration boilerplate so that the user do not have to care about it.

A typical header file would look like:

```cpp
//This file is Example.h
#pragma once

//Some includes
//...

#include "Generated/Example.rfk.h"

//Some code

File_GENERATED
```