## Reflect fields (member variables)
```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

class RFKClass() ExampleClass
{
    private:
        RFKField()
        static int i;

    protected:
        RFKField()
        float f;

    ExampleClass_GENERATED
};

File_GENERATED
```
```cpp
//Example.cpp
#include "Example.h"

int ExampleClass::i = 0;
```

## Retrieve fields/static fields metadata
This is explained in [this section](https://github.com/jsoysouvanh/Refureku/wiki/Structs-&-Classes#getfield--getfields--getstaticfield--getstaticfields).

## Available information
In rfk::Field and rfk::StaticField, you have access to the following fields (among others):
- id: unique id of this entity
- name: name of the variable
- properties: all simple and complex properties attached to the field
- type: struct containing information about the type of the field (including its archetype)
- memoryOffset (Field only): Offset in bytes of this field in the struct/class

## Available methods
```cpp
//Example.h
#pragma once

#include "Generated/Example.rfk.h"

class RFKClass() ExampleClass
{
    private:
        RFKField()
        static int i;

    protected:
        RFKField()
        float f;

    ExampleClass_GENERATED
};

File_GENERATED
```
```cpp
//Example.cpp
#include "Example.h"

int ExampleClass::i = 0;

//...

rfk::Class const& c = ExampleClass::staticGetArchetype();

rfk::Field const* f = c.getField("f");
rfk::StaticField const* i = c.getStaticField("i");
```

### getDataAddress
Retrieve the address of the field data. Field::getDataAddress needs an instance of the struct/class to find the correct data address. StaticField::getDataAddress doesn't need any instance.
```cpp
ExampleClass instance;

void* fAddr = f->getDataAddress(&instance); //address of f in instance
void* iAddr = i->getDataAddress(); //address of i (global)
```

### getData
StaticField::getData works exactly like [rfk::Variable::getData](https://github.com/jsoysouvanh/Refureku/wiki/Variables#getdata).
Field::getData is the same but needs a struct/class instance to get the data from.

```cpp
ExampleClass instance;
f->getData<float>(&instance);

i->getData<int>();
```

### setData
StaticField::setData works exactly like [rfk::Variable::setData](https://github.com/jsoysouvanh/Refureku/wiki/Variables#setdata).
Field::setData is the same but needs a struct/class instance to set the data to.

```cpp
ExampleClass instance;
f->setData(&instance, 42.0f);

i->setData(42);

f->getData<float>(&instance); //42.0f
i->getData<int>(); //42
```

### getAccess
Retrieve the access specifier of this field in the struct/class it was declared in.

```cpp
i->getAccess() == rfk::EAccessSpecifier::Private; //true
f->getAccess() == rfk::EAccessSpecifier::Protected; //true
```