Welcome to the UEDocumentation wiki!

Ubuntu

To change or limit the number of clang++ processes used for parallel build of the engine by the "mono" process:

Under ".config/Unreal Engine/UnrealBuildTools/"
Edit the file BuildConfiguration.xml

`<?xml version="1.0" encoding="utf-8" ?>`
`<Configuration xmlns="https://www.unrealengine.com/BuildConfiguration">`
	`<BuildConfiguration>`
	`</BuildConfiguration>`
	`<LocalExecutor>`
		`<MaxProcessorCount>6</MaxProcessorCount>`
	`</LocalExecutor>`
`</Configuration>`