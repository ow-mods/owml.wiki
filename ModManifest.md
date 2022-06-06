# ModManifest

The mod manifest is the file that "describes" the mod to OWML.

## Properties
### string `Filename`
The name of the DLL file, including extension. E.g. "QSB.dll"
### string `Patcher`
The name of the DLL file of the patcher. See Patchers.
### string `Author`
The author(s) of the mod.
### string `Name`
The name of the mod. E.g. "Quantum Space Buddies"
### string `UniqueName`
The unique identifier for this mod. Normally follows the standard of "Author.Name"
### string `Version`
The version of this mod.
### string `OWMLVersion`
The version of OWML that this mod was built on.
### string[] `Dependencies`
The list of mods that this mod depends on. These are the mods' unique names.
### bool `PriorityLoad`
Sets whether this mod should load before some other mods. See Load Order.
### string `ModFolderPath`
The absolute path to the folder the manifest is in. Has trailing `/`.
### string `AssemblyPath`
The absolute path to the .dll file of the mod.
### string `PatcherPath`
The absolute path to the .dll file of the patcher.