## Index
- [Integrate Refureku in your program](#integrate-refureku-in-your-program)
  - [Get the binaries](#get-the-binaries)
  - [Project settings](#project-settings)
  - [Generator configuration](#generator-configuration)
  - [Integration test](#integration-test)
- [Build Refureku from source](#build-refureku-from-source)
  - [Requirements](#requirements)
  - [Clone the repository](#clone-the-repository)
  - [Generate the project](#generate-the-project)
  - [Build the library and code generator](#build-the-library-and-code-generator)
  - [_(optional)_ Run the tests](#optional-run-the-tests)
- [Embed Refureku using Git submodules and CMake](#embed-refureku-using-git-submodules-and-cmake)
- [Common issues](#common-issues)

## Integrate Refureku in your program
Concrete integration examples with CMake and Visual Studio are available in [this repository](https://github.com/jsoysouvanh/RefurekuIntegration) (/LibraryIntegration).

### Get the binaries
First of all, [get the latest binaries](https://github.com/jsoysouvanh/Refureku/releases/latest) available for your platform, or [build Refureku from source](#build-refureku-from-source). Binaries are available for Windows, Linux and MacOS in the Releases section of the Github repository.

### Project settings
This step-by-step tutorial shows how to proceed with CMake, but it can be translated to any build system.

1. First, make sure you compile in C++17 or later:

```cmake
target_compile_features(MyAmazingProgram PUBLIC cxx_std_17)
```

2. Add Refureku headers:

```cmake
target_include_directories(MyAmazingProgram PUBLIC Path/To/Refureku/Include)
```

3. Link against Refureku:

```cmake
target_link_directories(MyAmazingProgram PRIVATE Path/To/Refureku/Bin)
target_link_libraries(MyAmazingProgram PRIVATE Refureku)
```

4. Make a custom event in your build system to run the Refureku code generator before each compilation:

```cmake
add_custom_target(RunRefurekuGenerator
	WORKING_DIRECTORY ${PROJECT_SOURCE_DIR}  #PROJECT_SOURCE_DIR is the path to the directory containing the Cmake with the project command
	COMMAND Path/To/RefurekuGenerator Path/To/RefurekuSettings.toml)

add_dependencies(MyAmazingProgram RunRefurekuGenerator)
```

> **Note:** A template RefurekuSettings.toml file is distributed in the binaries, and is also available in the git repository.  

### Generator configuration
The Refureku code generator shipped with the binaries uses the configuration stored in the RefurekuSettings.toml file to generate appropriate code for your program. If you want to customize further the generation process, you might want to [integrate the code generator](#TODO) yourself.  

The provided template contains all the available properties, but we are going to focus on the ones that **MUST** be set to enable reflection in our project, from top to bottom.

> **Note**: All the paths must be written between ''' '''' and must be absolute or relative to your **working directory** specified in the previous step (add_custom_target command in CMake). 

1. **toProcessDirectories**: A list of directories containing files with reflected entities. Just add your main include directory.

```toml
toProcessDirectories = [ '''./Include''' ] #Replace by the path to your include project's main include directory.
```

> **Note:** If your project contains a lot of non-reflected files, you might want to group all your reflected files in specific directories and use them in place of your global include directory to speed up the code generation process.

2. **ignoredDirectories**: A list of directories the generator should ignore. It is common to always ignore the output directory since we don't want to generate code for the generated code itself.

```toml
ignoredDirectories = [ '''./Include/Generated''' ]
```

3. **outputDirectory**: Directory in which the generator output files will be generated.

```toml
outputDirectory = '''./Include/Generated'''
```

4. **projectIncludeDirectories**: A list of all your project include directories. This list **MUST** absolutely contain all of your project include directories, or the generation will fail.

```toml
projectIncludeDirectories = [
  '''./Include''', #Our project include directory
  '''./Path/To/Refureku/Include'''  #Refureku include directory
]
```

5. **compilerExeName**: The compiler you are using to compile your program. Can be one of msvc, clang++ or g++. You can target a specific version of clang++ or g++, the only requirement being that it is a valid command when used in a terminal.

```toml
compilerExeName = "clang++"
```

### Integration test
Before running your program, make sure that the Refureku dynamic library is in a suitable directory (typically next to your executable), and that libclang is next to the RefurekuGenerator. Additionally, Windows users should make sure vswhere.exe is next to the RefurekuGenerator as well.  

We should be ready to test the integration! Add the following test file in your include directory:

```cpp
//IntegrationTest.h
#include "Generated/IntegrationTest.rfkh.h"

enum class ENUM() IntegrationTest {}

File_IntegrationTest_GENERATED
```

And in your main file:

```cpp
#include <cassert>

#include "Generated/IntegrationTest.rfks.h"

int main()
{
  assert(rfk::getDatabase().getFileLevelEnumByName("IntegrationTest") != nullptr);

  return 0;
}
```

If any problem occurs, make sure to check the build logs to track any warning / error issued by the code generator.  If it doesn't help, you can [open an issue here](https://github.com/jsoysouvanh/Refureku/issues).

## Build Refureku from source
### Requirements:
- CMake 3.15.0+
- A compatible compiler: MSVC Platform Toolset v141+ / GCC8.0.0+ / Clang 7.0.0+.

### Clone the repository
Clone the git repository **with its submodules**:

```shell
> git clone --recurse-submodules https://github.com/jsoysouvanh/Refureku.git
>
> cd Refureku
```

### Generate the project

```shell
> cmake -B Build/Release -DCMAKE_BUILD_TYPE=Release -G "<Generator>"
```
> **Note:** If you don't plan to run tests, you can add the `-DBUILD_TESTING=OFF` cmake option to build faster (the googletests dependency won't be fetched).

Most common generators include:
  - Visual Studio 15 2017
  - Visual Studio 16 2019
  - Unix Makefiles
  - Ninja
  - Type cmake -G for more information

> **Note:** If you use Visual Studio generator, the default target platform may vary so you should specify it explicitly. See the [generator documentation](https://cmake.org/cmake/help/v3.15/generator/Visual%20Studio%2016%202019.html) for more information.
> ```shell
> > cmake -B Build/Release -DCMAKE_BUILD_TYPE=Release -G "Visual Studio 16 2019" -A x64
> ```

### Build the library and code generator

```shell
> cmake --build Build/Release --config Release --target RefurekuGenerator Refureku
```

You will find built executables / shared libraries in **Refureku/Build/Release/Bin** and static libraries in **Refureku/Build/Release/Lib**.

### _(optional)_ Run the tests

```shell
> cmake --build Build/Release --config Release --target RefurekuTests
>
> cd Build/Release
> ctest -C Release -V -R RefurekuTests
```

> **Note:** The RefurekuTests target does not exist if you specified the `-DBUILD_TESTING=OFF` when generating the project. If you want to run tests, regenerate the project without this flag.

## Embed Refureku using Git submodules and CMake
### Add Refureku as a project submodule
```shell
> git submodule add https://github.com/jsoysouvanh/Refureku.git
```

> **Note:** There are several commandline options available to rename the cloned repository or clone it in a specific location of your repository. Check the [git-submodule command documentation](https://git-scm.com/docs/git-submodule) for more information.

### Include Refureku from your repository CMake
```cmake
add_subdirectory(Path/To/Refureku/Dir)
```

### Link your program to Refureku
```cmake
refureku_setup_target(
  TARGET MyAmazingProgram
  WORK_DIR ${PROJECT_SOURCE_DIR}
  RFK_SETTINGS_DIR_PATH ${PROJECT_SOURCE_DIR}
  RFK_SETTINGS_FILENAME "RefurekuSettings.toml"
)
```

The `refureku_setup_target` function already takes care of the linking phase as well as the code generation workflow, so you don't have to add anything else to your cmake.  
Note that `WORK_DIR`, `RFK_SETTINGS_DIR_PATH` and `RFK_SETTINGS_FILENAME` are optional arguments so you can omit them if you don't have specific values to provide.  

Once you've completed these steps, you can [setup the generator settings as described in this section](#generator-configuration).


## Common issues
1. On Linux systems, the shipped `libclang.so` library used by the code generator has other dependencies that might not be installed on your machine, resulting in an error when compiling/running the generator. Installing the missing libraries using the `apt-get install` command should fix the problem.