## Index
- [Reflect a class template](#reflect-a-class-template)
- [Retrieve a class template](#retrieve-a-class-template)
- [Retrieve a class template instantiation](#retrieve-a-class-template-instantiation)

## Reflect a class template
When a class template is reflected, the class template itself as well as all its instantiations within the program are actually reflected.  

```cpp
template <typename T, typename U>
class CLASS() ExampleClassTemplate
{
    ExampleClassTemplate_T_U_GENERATED
};

File_ExampleClassTemplate_GENERATED

//After end file macro
template class CLASS() ExampleClassTemplate<void, void>;
```

Reflecting a class template is slightly different than reflecting a simple class:  
1. The generated class macro must include the name of template parameters

```cpp
ExampleClassTemplate_T_U_GENERATED //T and U are included in the name
```

2. One explicit instantiation must be written right after the file end macro.

```cpp
//Provided template arguments do not matter, but they must be valid
template class CLASS() ExampleClassTemplate<void, void>;
```

3. If the template parameters include different template parameter types (at least 2 of type template parameters, non-type template parameters and template template parameters), the user must manually define the base getArchetype overload for that template configuration in the rfk namespace **BEFORE** declaring the template class.

```cpp
namespace rfk
{
    template <template <typename, std::size_t> typename>
    rfk::Archetype const* getArchetype() noexcept { return nullptr; }
}

//T is a type template parameter and Size is a non-type template parameter
//Must define the getArchetype beforehand
template <typename T, std::size_t Size>
class CLASS() Array
{
    Array_T_Size_GENERATED
};

File_Array_GENERATED //End file macro

template class CLASS() Array<int, 0u>;
```

> **Note**: The auto keyword for non-type template parameters is not supported and will lead to compilation errors.

## Retrieve a class template
### By name

```cpp
rfk::Class const* c = rfk::getDatabase().getFileLevelClassByName("Array");

rfk::ClassTemplate const* ct = rfk::classTemplateCast(c);
```

### By Id

```cpp
rfk::ClassTemplate const* ct = rfk::classTemplateCast(rfk::getDatabase().getClassById(classTemplateId));
```

### By static type

```cpp
rfk::ClassTemplate const* ct = rfk::classTemplateCast(rfk::getArchetype<Array>());
```

> **Note**: Variables and methods of class templates do not exist (they have no address) until they are instantiated, so the rfk::ClassTemplate do not reference them.

## Retrieve a class template instantiation
All instantiations of a reflected class template within the program are automatically reflected, whether the instantiation happened in a header or a source file. Say we have this statement written somewhere:

```cpp
Array<int, 42u> array;
```

### By Name

```cpp
rfk::ClassTemplate const* ct = rfk::classTemplateCast(rfk::getDatabase().getFileLevelClassByName("Array"));

//Build a list of template arguments
rfk::TypeTemplateArgument arg1(rfk::getDatabase().getFundamentalArchetypeByName("int"));
std::size_t arg2Value = 42u;
rfk::NonTypeTemplateArgument arg2(arg2Value);
rfk::TemplateArgument const* templateArgs[] = { &arg1, &arg2 };

//Find the instantiation
rfk::ClassTemplateInstantiation const* inst = ct->getTemplateInstantiation(templateArgs);
```

### By Id

```cpp
rfk::ClassTemplateInstantiation const* inst = rfk::classTemplateInstantiationCast(rfk::getDatabase().getClassById(classTemplateInstantiationId));
```

### By static type

```cpp
rfk::ClassTemplateInstantiation const* inst = rfk::getArchetype<Array<int, 42u>>();
```