Welcome to the UEDocumentation wiki!

Ubuntu

# Intellisense

## Module _API class macro

Error can be removed by defining the macro inside the c_cpp_properties.json file for the module.

```
{
    "configurations": [
        {
            "name": "UEScrollerTimeEditor Editor Linux Development (UEScrollerTime)",
            "intelliSenseMode": "clang-x64",
            "compileCommands": "/home/stuff/projects/UEScrollerTime/.vscode/compileCommands_UEScrollerTime.json",
            "cStandard": "c11",
            "cppStandard": "c++14",
            "defines": [
                "UESCROLLERTIME_API"
            ]
        }
    ],
    "version": 4
}
```

# UBT

## Parallelization

To change or limit the number of clang++ processes used for parallel build of the engine by the "mono" process:

Under ".config/Unreal Engine/UnrealBuildTools/"
Edit the file BuildConfiguration.xml


```xml
<?xml version="1.0" encoding="utf-8" ?>
<Configuration xmlns="https://www.unrealengine.com/BuildConfiguration">
	<BuildConfiguration>
	</BuildConfiguration>
	<LocalExecutor>
		<MaxProcessorCount>6</MaxProcessorCount>
	</LocalExecutor>
</Configuration>
```

