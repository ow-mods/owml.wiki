# ModBehaviour

The base class for all mods.

## Properties
- [IModHelper](https://github.com/amazingalek/owml/wiki/ModHelper) `ModHelper`
- object `Api`

## Public Methods
### virtual void Configure(IModConfig config)
Called every time the config file is updated. Override to dynamically update your mod when its config file changes.
### virtual object GetApi()
Sets the `Api` property. Override to supply your mod's API.
### IList\<IModBehaviour\> GetDependants()
Returns a list of all enabled mods that depend on this mod.
### IList\<IModBehaviour\> GetDependencies()
Returns a list of all enabled mods that this mod depends on.