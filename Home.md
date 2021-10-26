[![documentation](https://img.shields.io/badge/API-documentation-ff69b4)](https://jsoysouvanh.github.io/Refureku/)

Welcome to the Refureku wiki!

Refureku is a powerful C++17 runtime reflection library. Is uses the [Kodgen](https://github.com/jsoysouvanh/Kodgen) code generator to generate reflection metadata and inject it in your program.

## Design goals
There are different approaches to add reflection to a C++ program:  
1. Write the reflected entities inside a macro that will parse the entity declaration and expand to the reflection metadata. This option completely alter the way to write entities (classes for example), and quickly becomes unreadble.
2. Declare entities first, and reflect each of them manually afterwards using macros. The code stays readable, however the user has to write everything twice, which is both time-consuming and error-prone.

Refureku uses a third approach that solves most of the above problems: code generation. The user annotates the entities they want to reflect, and when the project is compiled, reflected entities are parsed and c++ code is generated in separate files. The user just has to include the generated files in their own files, write a few macros, and done.  
This solution is not a pure win though. There is no simple and transparent way (yet) to add reflection to C++ and each approach has its own pros and cons.  

Refureku was initially developed with game engine development in mind, which greatly influenced the global design and architecture. The ability to generate and inject custom generated code without changing the project source files might be a reason to choose Refureku over another library.

## Special thanks
Special thanks to [Clément FAZILLEAU](https://github.com/cfazilleau) and [Maxime ROUFFET](https://github.com/mrouffet) for their precious feedbacks, and to [Jean-Daniel CHARDON](#TODO) for lending me a machine to fix MacOS support.