Generator code is customizable by adjusting settings and overriding available methods.

A wide range of settings are available in the FileParserFactory and the FileGenerator classes. However, for a simple use of the library, you will probably not have extra energy to spend in modifying/recompiling the generator source code. For that reason, most of the settings are editable from the RefurekuSettings.toml file. You can have a look at the different settings by reading [this section](https://github.com/jsoysouvanh/Kodgen#fileparserfactory) and [this section](https://github.com/jsoysouvanh/Kodgen#filegenerator).

If you are integrating Refureku generator to your program, you will find all the information you need in [Kodgen's README](https://github.com/jsoysouvanh/Kodgen#kodgen). Just keep in mind that you will need to extend Refureku classes **instead of** Kodgen ones.
