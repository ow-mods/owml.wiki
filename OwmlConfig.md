# OwmlConfig

Stores the config settings used by OWML, alongside extra utility paths.

## Properties :
- string `GamePath` : The absolute game path. The folder the .exe is in - e.g. `E:/steam/steamapps/common/Outer Wilds`
- bool `DebugMode` : Whether debug mode is enabled.
- bool `ForceExe` : If true, OWML runs the game exe directly. If false, OWML attempts to run the game through Steam/Epic.
- bool `IsSpaced` : The Steam install of Outer Wilds has the game folder as "Outer Wilds", whereas Epic has it has "OuterWilds".
- string `DataPath` : The absolute path to the Outer Wilds "..._Data" folder. Accounts for space in folder name.
- string `ExePath` : The absolute path to the Outer Wilds exe. Accounts for space in the exe name.
- string `ManagedPath` : The absolute path to the Outer Wilds "Managed" folder.
- string `PluginsPath` : The abolsute path to the Outer Wilds "Plugins" folder.
- string `OWMLPath` : The absolute path to where OWML is installed. E.g. `C:\\Users\\nebula\\AppData\\Roaming\\OWML\\`
- string `ModsPath` : The absolute path to the OWML "Mods" folder.
- string `LogsPath` : The absolute path to the OWML "Logs" folder.
- int `SocketPort` : The port that OWML uses to send logs to the console. Set automatically by the Mod Manager.