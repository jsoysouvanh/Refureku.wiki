## Overview
Entity is the base class that holds metadata about parts of your C++ code. Most of the framework classes inherit from the Entity class. Here is an overview of the inheritance relations between Refureku classes:
- [Entity](#)
  - [Archetype](https://github.com/jsoysouvanh/Refureku/wiki/Archetype)
    - [Struct](https://github.com/jsoysouvanh/Refureku/wiki/Structs-&-Classes)
      - [Class](https://github.com/jsoysouvanh/Refureku/wiki/Structs-&-Classes)
    - [Enum](https://github.com/jsoysouvanh/Refureku/wiki/Enums-&-Enum-values)
  - [EnumValue](https://github.com/jsoysouvanh/Refureku/wiki/Enums-&-Enum-values)
  - [Variable](https://github.com/jsoysouvanh/Refureku/wiki/Variables)
  - [Field](https://github.com/jsoysouvanh/Refureku/wiki/Fields)
  - [Function](https://github.com/jsoysouvanh/Refureku/wiki/Functions)
  - [Method](https://github.com/jsoysouvanh/Refureku/wiki/Methods)
  - [Namespace](https://github.com/jsoysouvanh/Refureku/wiki/Namespaces)

## Available information
In rfk::Entity, you have access to the following fields (among others):
- id: unique id for the entity
- name: name of the entity
- kind: kind of the entity. Thanks to this field, you can safely cast an entity object to a more concrete type.
- properties: collection of [properties](https://github.com/jsoysouvanh/Refureku/wiki/Properties) attached to the entity