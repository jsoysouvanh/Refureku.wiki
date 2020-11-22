By extending the code generator, user-defined properties have the possibility to generate and inject code into the target program.  
For example, imagine you want to make a Slider property that can only be used on floats. Thanks to property code generation, we would generate a compile-time check to make sure any field having this property is indeed a float. Let's see in a few steps how it works and how we can use it.  

1. First of all, [create a custom property](https://github.com/jsoysouvanh/Refureku/wiki/Custom-Properties) in your program. I'll make the full example with the Slider property stated above.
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

//If your property has 0 constructor taking arguments, include <Kodgen/Properties/DefaultSimplePropertyRule.h> instead
#include <Kodgen/Properties/DefaultComplexPropertyRule.h>

//If your property has 0 constructor taking arguments, inherit from DefaultSimplePropertyRule instead
class SliderPropertyRule : public kodgen::DefaultComplexPropertyRule
{
    public:
        SliderPropertyRule() noexcept;

        virtual std::string generateCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, void* userData) const noexcept override;
};
```

3. In the constructor definition, we just have to call the parent constructor with our property name (Slider in the example), and the entity target.
```cpp
//SliderPropertyRule.cpp
#include "SliderPropertyRule.h"

SliderPropertyRule::SliderPropertyRule() noexcept:
    kodgen::DefaultComplexPropertyRule("Slider", kodgen::EEntityType::Field | kodgen::EEntityType::Variable)
{}
```
Doing so, whenever the parser goes through a property named Slider attached to a field or a variable, this property rule will be detected, allowing to generate code.

4. Let's now implement the generateCode method to... generate code! The method takes 3 parameters:
    - entity: The entity the property is attached to in the parsed code;
    - property: The property detected by the property rule. In our case, the it is the slider property;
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