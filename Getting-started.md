**Pre-built binaries for Windows x64 are available [here](https://github.com/jsoysouvanh/Refureku/releases). If you want to use those, you can skip to step 3 (this is true for the [Library Integration part](#library-integration) as well as the [Parser/Generator Integration part](#parsergenerator-integration).**

>**Note:** Refureku integration examples are available [here](https://github.com/jsoysouvanh/Refureku/tree/master/Refureku/Examples).

### Requirements:
- CMake 3.15.0+ (if you build the library from source).
- A compatible compiler: MSVC Platform Toolset v141+ / GCC8.0.0+ / Clang 7.0.0+.

### Library integration
1. Pull the repository
2. Compile the library and the generator following these steps:
	- At the root of the Refureku folder, open a terminal
		- cmake -B Build/Release -DCMAKE_BUILD_TYPE=Release -G "\<Generator\>"
			> Most common generators include:
			> - Visual Studio 15 2017 -> cmake -B Build/Release -DCMAKE_BUILD_TYPE=Release -G "Visual Studio 15 2017" -A x64
			>**Note:** If you use Visual Studio generator, you must explicitely specify the target architecture using -A x64
			> - Unix Makefiles
			> - Ninja -> cmake -B Build/Release -DCMAKE_BUILD_TYPE=Release -G "Ninja"
			> - Type cmake -G for more information
		- cmake --build Build/Release --config Release --target **RefurekuGenerator Refureku**
	- If you're compiling your project in debug mode, you will also probably need the debug version too:
		- cmake -B Build/Debug -DCMAKE_BUILD_TYPE=Debug -G "\<Generator\>"
		- cmake --build Build/Debug --config Debug --target **Refureku**
	- You will find the generator binaries in Build/Release/Bin/ and the library in Build/[Debug|Release]/Lib/
		> **Note:** On multiple configuration generators such as Visual Studio or XCode, an additional Debug/Release folder is generated.

3.  Add necessary header directories to your project settings:
    - Refureku header directory, located at /Refureku/Library/Include, or /Include from the binaries.

4.  Add library directories to your projet settings:
    - The directory containing Refureku.lib, located at /Build/[Debug|Release]/Lib/, or /Lib from the binaries.

5.  Link against:
    - Refureku.lib. Make sure you link against the Debug version of the library if you compile your project in Debug mode to prevent [this issue](#issue-1).

6. Update RefurekuSettings.toml located in /Build/Release/Bin/, or /Bin if you downloaded the binaries. You must at least specify:
	- [FileGeneratorSettings] outputDirectory = '''Path/To/An/Output/Directory'''
		> The output directory is the directory where metadata files will be generated. If the directory doesn't exist, the generator will try to create it. 
	- [FileGeneratorSettings] toParseDirectories = [ '''Path/To/Dir/To/Parse1''', ... ]
		> List of the directories containing header files to parse. These directories are recursively inspected.
	- [FileParserSettings] projectIncludeDirectories = [ '''Path/To/Refureku/Library/Include''', '''Path/To/Your/Project/Include/Dir1''', ... ]
		> Paths to your project's additional include directories. They are **absolutely necessary** to make sure the parser can find all included files.
	- **If the specified outputDirectory is in a parsed directory**, you should ignore it (you don't want to waste time parsing generated metadata do you?)
	[FileGeneratorSettings] ignoredDirectories = [ '''Path/To/An/Output/Directory''' ]
	> **Note:** All paths must be written between ''' ''', and be either absolute or relative to your workspace directory. Check out the [SimpleIntegration project](https://github.com/jsoysouvanh/Refureku/tree/master/Refureku/Examples/SimpleIntegration)'s [RefurekuSettings.toml](https://github.com/jsoysouvanh/Refureku/blob/master/Refureku/Examples/ThirdParty/Bin/RefurekuSettings.toml) for a concrete example.
	
7. Make the RefurekuGenerator run just before your project's compilation:
	- With CMake:
	```cmake
	# Run generator before compiling our own program
	add_custom_target(RunGenerator
				WORKING_DIRECTORY Your/Working/Directory
				COMMAND Path/To/The/RefurekuGenerator)
	add_dependencies(YourExecutable RunGenerator)
	```
	- With Visual Studio:
		> In Project properties > Build Events > Pre-Build Event, add the command Path\To\Executable\RefurekuGenerator.exe

8. Make sure you compile your project in C++17 or later.
9. Compile your project: you should see build logs from the RefurekuGenerator with a list of parsed files, or error logs if something went wrong. If you encounter errors, see the [Possible issues section](#possible-issues). If it doesn't help, don't hesitate to [open a new issue](https://github.com/jsoysouvanh/Refureku/issues).

### Parser/Generator integration
1. Pull the repository
2. Compile the generator library following these steps:
	- At the root of the Refureku folder, open a terminal
		- cmake -B Build/Release -DCMAKE_BUILD_TYPE=Release -G "\<Generator\>"
			> Most common generators include:
			> - Visual Studio 15 2017 -> cmake -B Build/Release -DCMAKE_BUILD_TYPE=Release -G "Visual Studio 15 2017" -A x64
				>**Note:** If you use Visual Studio generator, you must explicitely specify the target architecture using -A x64
			> - Unix Makefiles
			> - Ninja -> cmake -B Build/Release -DCMAKE_BUILD_TYPE=Release -G "Ninja"
			> - Type cmake -G for more information
		- cmake --build Build/Release --config Release --target **RefurekuGeneratorLib**
	- If you're compiling your project in debug mode, you will also probably need the debug version too:
		- cmake -B Build/Debug -DCMAKE_BUILD_TYPE=Debug -G "\<Generator\>"
		- cmake --build Build/Debug --config Debug --target **RefurekuGeneratorLib**
	- You will find the built libraries in Build/[Debug|Release]/Lib/
		> **Note:** On multiple configuration generators such as Visual Studio or XCode, an additional Debug/Release folder is generated.

3.  Add necessary header directories to your project settings:
    - Kodgen header directory, located at /Refureku/Generator/Submodules/Kodgen/Include, or /ThirdParty/Include from the binaries.
    - Kodgen dependencies header directory, located at /Refureku/Generator/Submodules/Kodgen/ThirdParty/Include. If you downloaded the binaries, it is the same directory as above so you don't need to redo it.
    - RefurekuGenerator header directory, located at /Refureku/Generator/Include, or /Include/RefurekuGenerator from the binaries.

4.  Add library directories to your projet settings:
    - Kodgen.lib directory, located at /Build/[Debug|Release]/Lib/, or /ThirdParty/Lib from the binaries.
    - Kodgen dependencies library directory, located at /Refureku/Generator/Submodules/Kodgen/ThirdParty/x64/Static. If you downloaded the binaries, it is the same directory as above so you don't need to redo it.
    - RefurekuGeneratorLib.lib directory, located at /Build/[Debug|Release]/Lib/, or /Lib from the binaries.

5.  Link against:
    - clang.lib
    - Kodgen.lib: Make sure to use the Debug version if you compile your project in Debug mode
    - RefurekuGeneratorLib.lib: Make sure to use the Debug version if you compile your project in Debug mode

7.  Setup your project C++ compilation version to C++17 or later.
8.  Compile!
9.  Before running your program, make sure that the libclang dynamic library is located next to your executable. You should find it at /Refureku/Generator/Submodules/Kodgen/ThirdParty/x64/Shared, or /Bin from the binaries.

You should be able to run the following snippet:

```cpp
#include <Refureku/FileParser.h>
#include <Refureku/FileGenerator.h>
#include <Kodgen/Misc/DefaultLogger.h>

int main()
{
    rfk::FileParser	fileParser;
    rfk::FileGenerator	fileGenerator;

    //Set logger
    kodgen::DefaultLogger logger;

    fileParser.logger = &logger;
    fileGenerator.logger = &logger;

    //Parse
    kodgen::FileGenerationResult genResult = fileGenerator.generateFiles(fileParser, false);

    return 0;
}
```

### Possible issues
#### Issue 1
- If you compile your program in debug mode, your compiler might complain about library / debug level mismatchs. In that case, make sure to compile the Refureku library both in Debug and Release, and link against the debug version of the library when compiling your program in debug mode.
