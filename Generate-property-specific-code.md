By extending the code generator, user-defined properties have the possibility to generate and inject code into the target program.  
For example, imagine you want to make a Slider property that can only be used on floats. Thanks to property code generation, we would generate a compile-time check to make sure any field having this property is indeed a float. Let's see in a few steps how it works and how we can use it.  

**Before we actually write anything, it would be a good idea to read the [Kodgen README](https://github.com/jsoysouvanh/Kodgen) to better understand what we are going to use in the following steps.**

1. First of all, [create a custom property](https://github.com/jsoysouvanh/Refureku/wiki/Custom-Properties) in your program. Let's go through the full example with the Slider property stated above.
```cpp
//Slider.h
#pragma once

#include <Refureku/TypeInfo/Properties/PropertySettings.h>

#include "Generated/Slider.rfk.h"

struct RFKStruct(PropertySettings(rfk::EEntityKind::Field | rfk::EEntityKind::Variable))
    Slider : public rfk::Property
{
    float min = 0.0f;
    float max = 1.0f;

    Slider(float _min, float _max) noexcept:
        min{_min},
        max{_max}
    {}
    
    Slider_GENERATED
};

File_GENERATED
```

2. Then, we are going to extend the code generator to detect when our property is used, and make it generate code. **In the generator code**, let's create a new PropertyRule for our slider:
```cpp
//SliderPropertyRule.h
#pragma once

//If your property hasn't any constructor taking parameters, include <Kodgen/Properties/DefaultSimplePropertyRule.h> instead
#include <Kodgen/Properties/DefaultComplexPropertyRule.h>

//If your property hasn't any constructor taking parameters, inherit from DefaultSimplePropertyRule instead
class SliderPropertyRule : public kodgen::DefaultComplexPropertyRule
{
    public:
        SliderPropertyRule() noexcept;

        virtual std::string generateCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, void* userData) const noexcept override;
};
```

3. In the constructor definition, we just have to call the parent constructor with our property class name (wrote at step 1), and the targeted entities.
```cpp
//SliderPropertyRule.cpp
#include "SliderPropertyRule.h"

SliderPropertyRule::SliderPropertyRule() noexcept:
    kodgen::DefaultComplexPropertyRule("Slider", kodgen::EEntityType::Field | kodgen::EEntityType::Variable)
{}
```
Doing so, whenever the parser goes through a property named Slider attached to a field or a variable, this property rule will be detected, allowing to generate code.

4. Let's now implement the generateCode method to... generate code! The method takes 3 parameters:
    - entity: The entity the property is attached to in the parsed code.
    - property: The property detected by the property rule. In our case, it is the slider property;
    - userData: Pointer to a rfk::PropertyCodeGenData provided by Refureku to determine where in the generated file the code will be inserted;
The string returned by the method is the generated code that will be inserted in the file.

```cpp
//SliderPropertyRule.cpp
#include <Kodgen/InfoStructures/VariableInfo.h>
#include <RefurekuGenerator/Properties/CodeGenData/PropertyCodeGenData.h>

std::string SliderPropertyRule::generateCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, void* userData) const noexcept
{
    //First, cast the userData to a PropertyCodeGenData* to check where the result is going to be inserted in the generated file
    rfk::PropertyCodeGenData* data = reinterpret_cast<rfk::PropertyCodeGenData*>(userData);

    //For the slider, we want to check that the entity type is a float at compile time, so we will use a static_assert, which can be used pretty much anywhere
    //For the example, I chose to put it in the PrePropertyAdd
    if (data->getCodeGenLocation() == rfk::ECodeGenLocation::PrePropertyAdd)
    {
        //We know that the entity is a field or a variable, so we can cast the entity parameter to the concrete type and get info from it
        //FieldInfo inherits from VariableInfo so it's safe to cast entity to VariableInfo
        kodgen::VariableInfo const& var = static_cast<kodgen::VariableInfo const&>(entity);
    
        return "static_assert(std::is_same_v<float, " + var.type.getName() + ">, \"Slider can only be used on float fields and variables.\");";
    }

    //When the code is not generated at "PrePropertyAdd" location, we don't generate any code for the Slider property.
    return "";
}
```

> **Note:** The returned string is usually inserted inside macros, so it is not safe to use the \n character as it will break the macro, hence breaking the whole generated code. The only location where it is safe to use \n is the FileHeader.

5. Finally, we need to add the SliderPropertyRule to our FileParserFactory:
```cpp
#pragma once

#include <RefurekuGenerator/Parsing/FileParserFactory.h>
#include <RefurekuGenerator/Parsing/FileParser.h>

#include "SliderPropertyRule.h"

class YourFileParserFactory : public rfk::FileParserFactory<rfk::FileParser>
{
    private:
        SliderPropertyRule _sliderPropertyRule;

    public:
        YourFileParserFactory() noexcept
        {
            //If your property is a simple property (property that only has a parameterless constructor),
            //add the rule to parsingSettings.propertyParsingSettings.simplePropertyRules instead
            parsingSettings.propertyParsingSettings.complexPropertyRules.emplace_back(&_sliderPropertyRule);
        }
};
```

## More about the generateCode method
With a simple example like the Slider one, it is hard to demonstrate all the possibilities the generateCode method can offer. In this section, we will uncover in more detail the information we have to generate code.

First, we wrote the following code in the example:
```cpp
rfk::PropertyCodeGenData* data = reinterpret_cast<rfk::PropertyCodeGenData*>(userData);
```
Depending on the code gen location (accessible through data->getCodeGenLocation()), the type of userData is different, and casting to the most concrete type allows to access more information than we already have in the data variable. To demonstrate all the possibilities, we could write something like this:
```cpp
#include <RefurekuGenerator/Properties/CodeGenData/PropertyCodeGenData.h>
#include <RefurekuGenerator/Properties/CodeGenData/PropertyCodeGenPropertyAddData.h>
#include <RefurekuGenerator/Properties/CodeGenData/PropertyCodeGenFileHeaderData.h>
#include <RefurekuGenerator/Properties/CodeGenData/PropertyCodeGenClassFooterData.h>
#include <RefurekuGenerator/Properties/CodeGenData/PropertyCodeGenFileFooterData.h>

std::string generateCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, void* userData) const noexcept override
{
    std::string generatedCode;
    rfk::PropertyCodeGenData* data = reinterpret_cast<rfk::PropertyCodeGenData*>(userData);

    if (data->getCodeGenLocation() == rfk::ECodeGenLocation::FileHeader)
    {
        rfk::PropertyCodeGenFileHeaderData* concreteData = reinterpret_cast<rfk::PropertyCodeGenFileHeaderData*>(userData);
    }
    else if (data->getCodeGenLocation() == rfk::ECodeGenLocation::PrePropertyAdd ||
             data->getCodeGenLocation() == rfk::ECodeGenLocation::PostPropertyAdd)
    {
        rfk::PropertyCodeGenPropertyAddData* concreteData = reinterpret_cast<rfk::PropertyCodeGenPropertyAddData*>(userData);
        
        //We could imagine that when we add our property, we automatically add another dependent property to the entity
        generatedCode += "static DependentPropertyType p;"; //declare the property
        generatedCode += concreteData->accessEntityVariable() + "addProperty(&p);"; //add it to the entity in the generated code
        
        //We can also access the property in the generated code and do things with it
        generatedCode += concreteData->accessPropertyVariable() + "min += 2.0f;"; //add 2 to the min field of the slider property
    }
    //... the same goes on for PropertyCodeGenClassFooterData and PropertyCodeGenFileFooterData

    return generatedCode;
}
```

Regarding the entity parameter, we wrote the following in the example:
```cpp
kodgen::VariableInfo const& var = static_cast<kodgen::VariableInfo const&>(entity);
```

It is indeed possible to cast the entity to a more concrete type depending on the entity.entityType value. If your property targets a single type of entity, you can cast it right away to the type you expect:
- Struct / Class -> cast to kodgen::StructClassInfo const& (Kodgen/InfoStructures/StructClassInfo.h)
- Enum -> cast to kodgen::EnumInfo const& (Kodgen/InfoStructures/EnumInfo.h)
- EnumValue -> cast to kodgen::EnumValueInfo const& (Kodgen/InfoStructures/EnumValueInfo.h)
- Variable -> cast to kodgen::VariableInfo const& (Kodgen/InfoStructures/VariableInfo.h)
- Field -> cast to kodgen::FieldInfo const& (Kodgen/InfoStructures/FieldInfo.h)
- Function -> cast to kodgen::FunctionInfo const& (Kodgen/InfoStructures/FunctionInfo.h)
- Method -> cast to kodgen::MethodInfo const& (Kodgen/InfoStructures/MethodInfo.h)
- Namespace -> cast to kodgen::NamespaceInfo const& (Kodgen/InfoStructures/NamespaceInfo.h)

The property parameter works the same and can be cast to:
- kodgen::SimpleProperty const& (Kodgen/Properties/SimpleProperty.h)
- kodgen::ComplexProperty const& (Kodgen/Properties/ComplexProperty.h)

It is especially interesting in the case of complex properties as we can generate code based on the arguments of the property, by iterating over the ComplexProperty::subProperties vector.