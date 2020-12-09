Welcome to the UEDocumentation wiki!

Ubuntu



# Intellisense

## API class macro

For projects that will not be modular (i.e. most games), the macro [PROJECTNAME]_API can be deleted from the class declaration.

```
UCLASS()
class [PROJECTNAME]_API MyActor : public AActor
```

Error can be removed by defining the macro inside the c_cpp_properties.json file for the module.

```
{
    "configurations": [
        {
            "name": "Config name (PROJECTNAME)",
            "intelliSenseMode": "clang-x64",
            "compileCommands": "/home/projects/PROJECTNAME/.vscode/compileCommands_PROJECTNAME.json",
            "cStandard": "c11",
            "cppStandard": "c++14",
            "defines": [
                "PROJECTNAME_API"
            ]
        }
    ],
    "version": 4
}
```



# Plugins

When disabling plugins, the plugins are disabled for the whole engine. When starting the "UE4Editor", the engine will try to run with the default plugins but will find they have been disabled through another project and throw "LogModuleManager" errors.

## Disabling by default

Plugins can be disabled by default for new projects. This can also help when getting errors at startup from the "LogModuleManager".

```
LogModuleManager: Warning: ModuleManager: Unable to load module 'WebMMoviePlayer'  - 0 instances of that module name found.
```

In this case, find the plugin folder under "Engine/Plugins/Runtime/" and edit the .uplugin file to disable the plugin by default, using:

```
"EnabledByDefault": false,
```

## Disabling in new project

If the UEEditor is failing to start, open an existing project (that has only the required plugins), and select "new project" from the menu.

This will start the project wizard, complete the wizard and the project will fail to start afterwards because of the missing plugins, but you will have generated the project files including the .uproject.

You can then copy the plugins information from the previous uproject to the new one, which will disable the plugins similarly to your other project.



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

