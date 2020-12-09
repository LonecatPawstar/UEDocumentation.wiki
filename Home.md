Welcome to the UEDocumentation wiki!

Ubuntu



# Intellisense

## API class macro

For projects that will not be modular (i.e. most games), the macro [PROJECTNAME]_API can be deleted from the class declaration.

```
UCLASS()
class [PROJECTNAME]_API MyActor : public AActor
```

Error can be removed by defining macros inside the c_cpp_properties.json file for the module.



# Plugins

## Unable to load errors / disabled plugins

When disabling plugins and if rebuilding the C++ code of your project/engine, you can end up in a situation where the plugins aren't available/compiled.

When starting the "UE4Editor", the engine will try to run with the default plugins but will find they are unavailable in the Engine folders and throw "LogModuleManager" errors.

### Compiling fix

You can recompile the engine and the plugins. 

### Default for new projects

Plugins can be disabled by default for all new projects.

```
LogModuleManager: Warning: ModuleManager: Unable to load module 'WebMMoviePlayer'  - 0 instances of that module name found.
```

In this case, find the plugin folder under "Engine/Plugins/Runtime/" and edit the .uplugin file to disable the plugin by default, using:

```
"EnabledByDefault": false,
```

### New project copy/paste

If the UEEditor is failing to start because the defaults plugins are unavailable for your current build, open an existing project (that has the required plugins), and select "new project" from the menu.

This will start the project wizard, complete the wizard and the project will fail to start afterwards because of the missing plugins, but you will have generated the project files including the .uproject.

You can then copy the plugins information from the previous working .uproject file into the new .uproject file, which will disable the plugins similarly exactly as in your other project.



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

# VSCode

## ignore file

Basic .ignore file:
```
.vscode
Content
Intermediate
```


# DEFAULTS CONTENTS

## .code-workspace file

```
{
	"folders": [
		{
			"name": "[project name]",
			"path": "."
		},
		{
			"name": "UE4",
			"path": "/[path]/UnrealEngine"
		}
	],
	"settings": {
		"typescript.tsc.autoDetect": "off"
	},
	"extensions": {
		"recommendations": [
			"ms-vscode.cpptools",
			"ms-dotnettools.csharp",
			"vadimcn.vscode-lldb",
			"ms-vscode.mono-debug"
		]
	}
}
```

## c_cpp_properties.json

```
{
    "configurations": [
        {
            "name": "[project name]Editor Editor Linux Development ([project name])",
            "intelliSenseMode": "clang-x64",
            "compileCommands": "/[path]/[project name]/.vscode/compileCommands_[project name].json",
            "cStandard": "c11",
            "cppStandard": "c++14"
        }
    ],
    "version": 4
}
```

## .uproject file

```
{
	"FileVersion": 3,
	"EngineAssociation": "{00048C11-08D8-966F-DA52-468291A3B9ED}",
	"Category": "",
	"Description": "",
	"Modules": [
		{
			"Name": "[project name]",
			"Type": "Runtime",
			"LoadingPhase": "Default"
		}
	]
}
```