- [Using Refureku in a static library](#using-refureku-in-a-static-library)
- [Protected and private inheritance](#protected-and-private-inheritance)
- [Virtual inheritance](#virtual-inheritance)
- [Class template anonymous parameters](#class-template-anonymous-parameters)
- [Class template nested archetypes](#class-template-nested-archetypes)

## Using Refureku in a static library
Refureku does not work well when used inside a static library. This is due to how c++ static libraries actually work. All symbols are exported in the static library, but only symbols that are referenced somewhere in the final program are conserved.  
Refureku generates registerers objects to register reflected entities to the database, and since these objects are not referenced in the program (they are not meant to be referenced), they are discarded during linking.

Now, it looks like using a single symbol from a source file pulls all its symbols in the final executable. This is not based on any standard behaviour, but only on experimentations using Visual Studio. Depending on the used compiler/linker, behaviour might differ.

## Protected and private inheritance
Protected and private inheritance are not completely supported by Refureku. Specifically, it can't handle reflected fields propagation and will produce a compilation error. Using protected/private inheritance on classes without fields should not cause any problem.

## Virtual inheritance
Virtual inheritance is not supported by Refureku. Internally, Refureku computes at compile time the memory offset between classes being part of the same inheritance tree for its dynamicCast implementation. In the case of virtual inheritance, there's no way to retrieve this memory offset at compile time, causing a crash at startup.

## Class template anonymous parameters
Name of template parameters are used in the generated code, and anonymous template parameters are therefore not supported.

## Class template nested archetypes
As of now, archetype-like entities (structs, classes, enums) can't be reflected when nested in class templates.