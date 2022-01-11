# Get started
Use the [Outer Wilds Mod Template](https://github.com/Raicuparta/ow-mod-template) to create a new mod project. Follow the instructions in the [readme](https://github.com/Raicuparta/ow-mod-template#readme) to get started with it.

If you don't want to use the template, you can create the project from scratch:
1. Create a class library project targeting .Net Framework 4.8.
2. Install the [OWML Nuget package](https://www.nuget.org/packages/OWML/).
3. Install the [OuterWildsGameLibs Nuget package](https://www.nuget.org/packages/OuterWildsGameLibs/).
4. Inherit from ModBehaviour.

You can have any number of classes/projects you want, but only one ModBehaviour per mod.

# Sample mods

Some mods are included as examples/inspiration.

|Sample mod|Description|
|----------|-----------|
|OWML.EnableDebugMode|Enables the built-in debug mode in the game. Highlights: cycle through debug UIs with F1, warp to planets with the number keys, and explode the sun with the End key. Disabled by default.|
|OWML.LoadCustomAssets|Showcases loading of custom 3D objects and audio. Click the left mouse button to shoot rubber ducks. This is included in source code, but not in releases. Enabled by default.|

# Magic methods

ModBehaviour is a Unity MonoBehaviour. Unity will call whichever magic Unity methods are on there, such as Awake, Start, Update and FixedUpdate. See the [Unity doc](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) for more info.

Your initial logic goes in Start, called by Unity. You'll have access to the mod helper at that time. Example:

~~~~cs
public class TestMod : ModBehaviour
{
    private void Start()
    {
        ModHelper.Console.WriteLine($"In {nameof(TestMod)}!");
    }
}
~~~~

# Mod helper

The mod helper contains useful helper classes:

|Helper|Description|
|------|-----------|
|Logger|Logs to file: Logs\OWML.Log.txt|
|Console|Prints to the console (via Logs\OWML.Output.txt...)|
|Events|Allows listening to events, such as Awake and Start of MonoBehaviours. Uses HarmonyHelper.|
|HarmonyHelper|Helper methods for Harmony, such as extending a method with another, and changing or removing the contents of a method.|
|Assets|Loads custom 3D objects and audio.|
|Menus|Add custom buttons to menus.|
|Storage|Save and load data.|
|Config|The config for your mod, from config.json or default-config.json.|
|Interaction|Interact between mods.|

Note: ModHelper can not be used in Awake, it's not initialized yet at that time.

# Patch methods

HarmonyHelper is a wrapper for [HarmonyX](https://github.com/BepInEx/HarmonyX), a library for patching C# methods in-memory. It contains the following helper methods:
* AddPrefix: adds your method to the beginning of the method you want to patch.
* AddPostfix: adds your method to the end of the method you want to patch.
* Transpile: changes the original method.

For all three methods, these are the arguments:
* T: the class you want to patch.
* methodName: the method you want to patch.
* patchType: the type of your patch class.
* patchMethodName: the name of your patch method in your patch class.

See the [HarmonyX documentation](https://github.com/BepInEx/HarmonyX/wiki) and the implementation of [ModEvents](https://github.com/amazingalek/owml/blob/master/src/OWML.ModHelper.Events/ModEvents.cs) for examples. See [this guide](https://gist.github.com/pardeike/c02e29f9e030e6a016422ca8a89eefc9) for transpiling.

# Events

If the patch methods seem too complicated for you, you can try using OWML's event helper, which allows you to attach events to some common Unity lifecycle methods. It's recommended that you stick to the patch methods if you're able to, but this event helper can be of use if you only have some simple cases to handle.

Start in your ModBehaviour will be called when the game starts (at the title menu), which is usually too early for what you want to do. The mod helper contains events we can use to know when certain things happen. Here we add an event for when Flashlight has started, which would be useful if we want to make a mod that depends on the flashlight (for instance, a mod to change the flashlight behavior):

~~~~cs
private void Start()
{
	ModHelper.Events.Subscribe<Flashlight>(Events.AfterStart);
	ModHelper.Events.OnEvent += OnEvent;
}

// This gets called for all subscribed events.
private void OnEvent(MonoBehaviour behaviour, Events ev)
{
	ModHelper.Console.WriteLine("Behaviour name: " + behaviour.name);

        // We filter for the specific event we're interested in.
	if (behaviour.GetType() == typeof(Flashlight) && ev == Events.AfterStart)
	{
                Here we can have our code that modifies the flashlight behavior.
		ModHelper.Console.WriteLine("Flashlight has started!");
	}
}
~~~~

# Load custom assets

See the sample mod OWML.LoadCustomAssets.

ModHelper.Assets lets you load assets at runtime in two different ways: directly and through asset bundles

## Direct import

If you just want to add some simple stuff to the game, like a simple 3D object or some audio, that's easy. Just put your custom assets in your mod folder, then load them like this:
~~~~cs
var duckAsset = ModHelper.Assets.Load3DObject("duck.obj", "duck.png");
duckAsset.OnLoaded += duck => ...

var audioAsset = ModHelper.Assets.LoadAudio("blaster-firing.wav");
audioAsset.OnLoaded += audioSource => ...
~~~~

Supported asset types:

|Asset type|Compatibility|
|----------|-------------|
|3D models|.obj is supported, using [this script](https://wiki.unity3d.com/index.php?title=ObjImporter).|
|Images|Most formats are supported, using Unity's [WWW](https://docs.unity3d.com/ScriptReference/WWW.html).|
|Audio|Wav is supported using [WWW](https://docs.unity3d.com/ScriptReference/WWW.html). Mp3 is supported using [NAudio-Unity](https://github.com/WulfMarius/NAudio-Unity).|

## Asset bundles

The mod helper also supports loading asset bundles. This allows you to create complex stuff in your own Unity project and import it into OW. With this approach, there's no limit to what you can load into the game.

1. Create a Unity project in Unity 2019.4.27.
2. Create what you want.
3. Create the asset bundle:
    1. Make prefabs out of your stuff.
    2. Click a prefab and find "Asset Bundle" at the bottom of the inspector.
    3. Create a new Asset Bundle: New..., give it a name, like somebundle.
    4. Make sure all prefabs are in this asset bundle.
4. Build the bundle: https://docs.unity3d.com/2019.4/Documentation/Manual/AssetBundles-Workflow.html
5. Find the bundle files in your project folder, like somebundle and somebundle.manifest.
6. Copy these files to your mod folder.

Load assets from your asset bundle like this:
~~~~cs
var assetBundle = ModHelper.Assets.LoadBundle("somebundle");
var something = assetBundle.LoadAsset<GameObject>("Whatever");
~~~~

[More info about asset bundles](https://docs.unity3d.com/Manual/AssetBundles-Workflow.html).

# Customize menus

With ModHelper.Menus you can interact with buttons and sub menus of the main menu and pause menu.

Instead of listing the **very many** methods and events, here's an example:

~~~~cs
private void Start()
{
    ModHelper.Menus.MainMenu.OnInit += DoMainMenuStuff;
    DoMainMenuStuff();
    ModHelper.Menus.PauseMenu.OnInit += DoPauseMenuStuff;
}

private void DoMainMenuStuff()
{
    var button = ModHelper.Menus.MainMenu.ResumeExpeditionButton.Duplicate("OWO");
    button.OnClick += () => ModHelper.Menus.MainMenu.OptionsMenu.InputTab.Open();
}

private void DoPauseMenuStuff()
{
    var owoMenu = ModHelper.Menus.PauseMenu.Copy("OWO");
    var openInputButton = ModHelper.Menus.PauseMenu.ResumeButton.Duplicate("OWO");
    openInputButton.OnClick += () => owoMenu.Open();
}
~~~~

In the example, we add a button called "OWO" to the main menu which opens the input tab of the options menu when clicked, and another to the pause menu which opens a new menu with title "OWO", based on the pause menu. 

Note: the main menu is already loaded when the game starts. This is why we do menu stuff right away in the example, as well as when the main menu initializes, which happens if the game restarts.

A proper list of methods and events, as well as better examples, is coming at some point.

# Load and save data

Put a JSON file in your mod folder and load and save it like so:
~~~~cs
var saveFile = ModHelper.Storage.Load<SaveFile>("savefile.json");
...
ModHelper.Storage.Save(saveFile, "savefile.json");
~~~~

# Mod config

If your mod contains a config file, it can be used to configure your mod.

When your mod is loaded, Configure will be called. It's a virtual (optional) method. Example:

~~~~cs
public override void Configure(IModConfig config)
{
    ToggleMusic(config.GetSettingsValue<bool>("enableMusic"));
    _isDucksEnabled = config.GetSettingsValue<bool>("enableDucks");
    _isCubesEnabled = config.GetSettingsValue<bool>("enableCubes");
}
~~~~

The config file (config.json) is generated based on a default config file (default-config.json), to avoid overwriting config when updating mods. Mods are intended to only provide the default config file (default-config.json).

## Config menus

A menu for your mod is automatically created based on your config file. Here's an example that uses various UI elements:

~~~~js
{
  "enabled": true, // toggle
  "settings": {
    "enableMusic": true,
    "enableDucks": { // toggle with explicit labels
      "type": "toggle",
      "value": true,
      "yes": "Quack",
      "no": "Queck",
      "title": "Enable Ducks"
    },
    "enableCubes": false,
    "alphabet": "abc", // text input field
    "speed": 10, // number input field
    "power": { // slider
      "type": "slider",
      "value": 10,
      "min": 0,
      "max": 20
    },
    "enableSuperMode": {
      "type": "toggle",
      "value": true,
      "yes": "Absolutely",
      "no": "Na-ah!",
      "title": "Enable Super Mode"
    }
  }
}
~~~~

When OK'ing the menu, Configure is called again.

If at least one mod requires VR, OWML will patch the game to be "VR enabled".

# Manifest

Add a manifest file called manifest.json. Example:

~~~~js
{
  "filename": "OWML.EnableDebugMode.dll",
  "author": "Alek",
  "name": "EnableDebugMode",
  "uniqueName": "Alek.EnableDebugMode",
  "version": "0.1",
  "owmlVersion": "0.3.4",
  "dependencies" : [ "Alek.LoadCustomAssets" ]
}
~~~~

# Tips and tricks

## Multiple MonoBehaviours

Your mod can contain more MonoBehaviors which can be added dynamically:
~~~~cs
AddComponent<SomeBehaviour>();
~~~~

## Decompile the game

Use [dnSpy](https://github.com/0xd4d/dnSpy) to browse the game code and learn how the game ticks. Open {gamePath}\OuterWilds_Data\Managed\Assembly-CSharp.dll in dnSpy.

## Use the publicized assembiles to read/write private fields

By using the [OuterWildsGameLibs Nuget package](https://www.nuget.org/packages/OuterWildsGameLibs/), all private methods and properties will be converted to public. This way, you can read and write to them without using costly reflection. To allow for this, you'll need to edit your project settings in Visual Studio and enable the "Allow unsafe code" checkbox. You can find this option in the project properties, under each configuration (Debug / Release). Make sure to change it for both configurations.

## Extract Unity project

Use a tool such as [UtinyRipper](https://github.com/mafaca/UtinyRipper) to convert the game back into a Unity project. It won't be in a runnable state, but you'll be able to poke around the scenes in the Unity editor. 

## Reflection

The [OuterWildsGameLibs Nuget package](https://www.nuget.org/packages/OuterWildsGameLibs/) only publicizes the Outer Wilds libraries. Default Unity libraries aren't publicized. If you need to read/write private stuff in those, you'll need to use [reflection](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/reflection). Example:
~~~~cs
typeof(GUIMode).GetAnyField("_renderMode").SetValue(null, _renderValue);
~~~~

OWML.Events.dll contains extension methods for easy reflection. Get and set private variables like this:

~~~~cs
var foo = behaviour.GetValue<string>("_foo");
behaviour.SetValue<string>("_bar", foo);
~~~~

## Interact with other mods

You can use ModHelper.Interaction and ModBehaviour to interact between mods.

* `ModHelper.Interaction.GetDependants(string dependancyUniqueName)` returns a list of all the mods that depend on the given mod.
* `ModHelper.Interaction.GetDependencies(string uniqueName)` return a list of all the mods that the given mod depends on.
* `ModHelper.Interaction.GetMod(string uniqueName)` returns the ModBehaviour of the given mod.
* `ModHelper.Interaction.GetMod<T>(string uniqueName)` casts the given mod to the given interface.
* `ModHelper.Interaction.GetMods()` returns a list of every loaded mods, even mods that are disabled.
* `ModHelper.Interaction.ModExists()` returns true or false depending if a mod is loaded. (Not that it's enabled/disabled!)

In your mod, you can also do...
* `base.GetDependants()` - Returns a list of all the mods that depend on the current mod.
* `base.GetDependencies()` - Returns a list of the current mod's dependencies.

# Wanna contribute to OWML?

1. Clone or fork the repo from GitHub.
2. Make changes.
3. Build with Visual Studio or whatever.
4. Test the release in `src\OWML.Launcher\bin\[Debug/Release]\net48`
5. Make a PR