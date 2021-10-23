[![documentation](https://img.shields.io/badge/API-documentation-ff69b4)](https://jsoysouvanh.github.io/Refureku/)

Welcome to the Refureku wiki!

Refureku is a powerful C++17 RTTI free runtime reflection library based on [Kodgen](https://github.com/jsoysouvanh/Kodgen). It allows to retrieve information on namespaces, structs/classes, fields, methods, non-member variables, non-member functions, enums, and enum values at runtime.

It is separated into 2 distinct parts:
- The metadata parser and code generator, which parses C++ source code and generates metadata that will be injected back into source code using macros. This tool can either be built as a standalone executable or embedded in a program (for example a game engine) depending on your needs.
- The actual library which contains the framework classes to access and manipulate reflected data at runtime.

Special thanks to [Clément FAZILLEAU](https://github.com/cfazilleau) and [Maxime ROUFFET](https://github.com/mrouffet) for their precious feedbacks, and to [Jean-Daniel CHARDON](#TODO) for lending me a machine to fix MacOS support.