# Get started

1. Create a class library project targeting .Net Framework 3.5.
2. Install the [OWML Nuget package](https://www.nuget.org/packages/OWML/).
3. Reference the following files in {gamePath}\OuterWilds_Data\Managed:
    * Assembly-CSharp.dll
    * UnityEngine.CoreModule.dll
    * More Unity DLLs if needed
4. Inherit from ModBehaviour. 

You can have any number of classes/projects you want, but only one ModBehaviour per mod.

# Sample mods

Some mods are included as examples/inspiration. **They are all disabled by default. Enable in manifest.json.**

|Sample mod|Description|
|----------|-----------|
|OWML.EnableDebugMode|Enables the built-in debug mode in the game. Highlights: cycle through debug UIs with F1, warp to planets with the number keys, and explode the sun with the End key.|
|OWML.LoadCustomAssets|Showcases loading of custom 3D objects and audio. Click the left mouse button to shoot rubber ducks.|

# Magic methods

ModBehaviour is a Unity MonoBehaviour. Unity will call whichever magic Unity methods are on there, such as Awake, Start, Update and FixedUpdate. See the [Unity doc](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) for more info.

Your initial logic goes in Start, called by Unity. You'll have access to the mod helper at that time. Example:

~~~~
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
|?|More to come!|

Note: ModHelper can not be used in Awake, it's not initialized yet at that time.

# Events

Start in your ModBehaviour will be called when the game starts (at the title menu), which is usually too early for what you want to do. The mod helper contains events we can use to know when certain things happen. Here we add an event for when Flashlight has started, which is after the player has "woken up":

~~~~
private void Start()
{
	ModHelper.Events.AddEvent<Flashlight>(Events.AfterStart);
	ModHelper.Events.OnEvent += OnEvent;
}

private void OnEvent(MonoBehaviour behaviour, Events ev)
{
	ModHelper.Console.WriteLine("Behaviour name: " + behaviour.name);
	if (behaviour.GetType() == typeof(Flashlight) && ev == Events.AfterStart)
	{
		ModHelper.Console.WriteLine("Flashlight has started!");
	}
}
~~~~

# Patch methods

HarmonyHelper is a wrapper for Harmony, a library for patching C# methods in-memory. It contains the following helper methods:
* AddPrefix: adds your method to the beginning of the method you want to patch.
* AddPostfix: adds your method to the end of the method you want to patch.
* Transpile: changes the original method.

For all three methods, these are the arguments:
* T: the class you want to patch.
* methodName: the method you want to patch.
* patchType: the type of your patch class.
* patchMethodName: the name of your patch method in your patch class.

See the [Harmony doc](https://github.com/pardeike/Harmony) and the implementation of [ModEvents](https://github.com/amazingalek/owml/blob/master/OWML.ModHelper.Events/ModEvents.cs) for examples. See [this guide](https://gist.github.com/pardeike/c02e29f9e030e6a016422ca8a89eefc9) for transpiling.

# Load custom assets

See the sample mod OWML.LoadCustomAssets.

ModHelper.Assets lets you load assets at runtime in two different ways: directly and through asset bundles

## Direct import

If you just want to add some simple stuff to the game, like a simple 3D object or some audio, that's easy. Just put your custom assets in your mod folder, then load them like this:
~~~~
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

1. Create a Unity project in Unity 2018.1. (Asset Bundles were deprecated after that).
2. Create what you want.
3. Create the asset bundle:
    1. Make prefabs out of your stuff.
    2. Click a prefab and find "Asset Bundle" at the bottom of the inspector.
    3. Create a new Asset Bundle: New..., give it a name, like somebundle.
    4. Make sure all prefabs are in this asset bundle.
4. Build the bundle: 
    1. Install the Asset Bundle Browser: Window, Package Manager, All, Asset Bundle Browser, Install.
    2. Open Asset Bundle Browser: Window, Asset Bundle Browser.
    3. Click Build.
6. Find the bundle files in your project folder, like somebundle and somebundle.manifest.
6. Copy these files to your mod folder.

Load assets from your asset bundle like this:
~~~~
var assetBundle = ModHelper.Assets.LoadBundle("somebundle");
var something = assetBundle.LoadAsset<GameObject>("Whatever");
~~~~

[More info about asset bundles](https://docs.unity3d.com/Manual/AssetBundles-Workflow.html).

# Customize menus

With ModHelper.Menus you can interact with buttons and sub menus of the main menu and pause menu.

Instead of listing the **very many** methods and events, here's an example:

~~~~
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

A proper list of methods and events, as well as better examples, is coming soon.

# Mod config menu

A menu for your mod is automatically created based on your config file. Here's an example that uses various UI elements:

~~~~
{
  "enabled": true,
  "requireVR": false,
  "settings": {
    "enableMusic": true,
    "enableDucks": {
      "type": "toggle",
      "value": true,
      "yes": "Quack",
      "no": "Queck",
      "title": "Enable Ducks"
    },
    "enableCubes": false,
    "alphabet": "abc",
    "speed": 10,
    "power": {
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

# Load and save data

Put a JSON file in your mod folder and load and save it like so:
~~~~
var saveFile = ModHelper.Storage.Load<SaveFile>("savefile.json");
...
ModHelper.Storage.Save(saveFile, "savefile.json");
~~~~

# Mod config

If your mod contains a config file, it can be used to configure your mod.

When your mod is loaded, Configure will be called on it. It's a virtual (optional) method. Example:

~~~~
public override void Configure(IModConfig config)
{
    ToggleMusic(config.GetSetting<bool>("enableMusic"));
    _isDucksEnabled = config.GetSetting<bool>("enableDucks");
    _isCubesEnabled = config.GetSetting<bool>("enableCubes");
}
~~~~

When mod config UI is implemented, Configure will also be called when OK'ing the menu.

The config file (config.json) is generated based on a default config file (default-config.json), to avoid overwriting config when updating mods, and get new values from updates.

Mods are intended to only provide the default config file (default-config.json).

Example:
~~~~
{
  "enabled": true,
  "requireVR": false,
  "settings": {
    "enableMusic": true,
    "foo": "bar",
    "owo": 1337
  }
}
~~~~

The settings list must be defined as in the example, but can have values of any types. Note: whole numbers are parsed as type *long* and decimal numbers are of type *double*.

If at least one mod requires VR, OWML will patch the game to be "VR enabled".

# Manifest

Add a manifest file called manifest.json. Example:

~~~~
{
  "filename": "OWML.EnableDebugMode.dll",
  "author": "Alek",
  "name": "EnableDebugMode",
  "uniqueName": "Alek.EnableDebugMode",
  "version": "0.1",
  "owmlVersion": "0.3.4",
  "appIds": {
    "nexus": "1"
  }
}
~~~~

# Tips and tricks

## Multiple MonoBehaviours

Your mod can contain more MonoBehaviors which can be added dynamically:
~~~~
AddComponent<SomeBehaviour>();
~~~~

## Listen for inputs
~~~~
private void Update()
{
	if (Input.GetKeyDown(DebugKeyCode.cycleGUIMode))
	{
		ModHelper.Console.WriteLine("F1 pressed!");
	}
}
~~~~

## Decompile the game

Use [dnSpy](https://github.com/0xd4d/dnSpy) to browse the game code and learn how the game ticks. Open {gamePath}\OuterWilds_Data\Managed\Assembly-CSharp.dll in dnSpy.

## Reflection

Change private variables with [reflection](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/reflection). Example:
~~~~
typeof(GUIMode).GetAnyField("_renderMode").SetValue(null, _renderValue);
~~~~

OWML.Events.dll contains extension methods for easy reflection. Get and set private variables like this:

~~~~
var foo = behaviour.GetValue<string>("_foo");
behaviour.SetValue<string>("_bar", foo);
~~~~

## Store extra info about objects

Unity takes care of comparing MonoBehaviours, so you can have a Dictionary with MonoBehaviours as keys, and whatever extra info as the values:

~~~~
var someBehaviour = GetComponent<SomeBehaviour>();
var dict = new Dictionary<MonoBehaviour>();
dict.Add(someBehaviour, 1337);
var num = dict[someBehaviour];
~~~~