# Plugins
In 0.2 Beta 1 we have introduced a plugin system where you can inject DLLs into Naticord using a zip file. To make this work we have introduced a `plugin.json` for the information and the DLL of course with the functionality. Here's the file structure of the plugin

```
plugin.zip
| ExamplePlugin.dll
| plugin.json
```

The `plugin.json` file includes these:

```
{
    "Name": "ExamplePlugin",
    "Description": "This is an example plugin that demonstrates the plugin system.",
    "IsCSharpPlugin": false
}
```

Name and Description are quite obvious but `IsCSharpPlugin` defines if the DLL is C++ or C#. In our Example Plugin we make it so it is not (C++). When the plugin is added the code will inject the DLL. 

Note that the plugin system is still in beta and not finished, so don't complain if it doesn't work.