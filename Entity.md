## Overview
Entity is the base class that holds metadata about parts of your C++ code. Most of the framework classes inherit from the Entity class. Here is an overview of the inheritance relations between Refureku classes:
- [Entity](#)
  - [Archetype](https://github.com/jsoysouvanh/Refureku/wiki/Archetype)
    - [Struct](https://github.com/jsoysouvanh/Refureku/wiki/Struct-&-Class)
      - [Class](https://github.com/jsoysouvanh/Refureku/wiki/Struct-&-Class)
    - [Enum](https://github.com/jsoysouvanh/Refureku/wiki/Enum-&-EnumValue)
  - [EnumValue](https://github.com/jsoysouvanh/Refureku/wiki/Enum-&-EnumValue)
  - [Variable](https://github.com/jsoysouvanh/Refureku/wiki/Variable)
  - [Field](https://github.com/jsoysouvanh/Refureku/wiki/Field)
  - [Function](https://github.com/jsoysouvanh/Refureku/wiki/Function)
  - [Method](https://github.com/jsoysouvanh/Refureku/wiki/Method)
  - [Namespace](https://github.com/jsoysouvanh/Refureku/wiki/Namespace)

## Available information
In rfk::Entity, you have access to the following fields (among others):
- id: unique id for the entity
- name: name of the entity
- kind: kind of the entity. Thanks to this field, you can safely cast an entity object to a more concrete type.
- properties: collection of [properties](https://github.com/jsoysouvanh/Refureku/wiki/Properties) attached to the entity