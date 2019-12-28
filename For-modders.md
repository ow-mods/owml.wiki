# Get started

1. Create a class library project targeting .Net Framework 3.5.
2. Install the [OWML Nuget package](https://www.nuget.org/packages/OWML/).
3. Reference the following files in {gamePath}\OuterWilds_Data\Managed:
    * Assembly-CSharp.dll
    * UnityEngine.CoreModule.dll
    * More Unity DLLs if needed

Inherit from ModBehaviour. You can have any number of classes/projects you want, but only one ModBehaviour per mod.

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
|Storage|Save and load data.|
|?|More to come!|

Note: ModHelper can not be used in Awake, it's not initialized at that time.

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

# Load custom assets

See the sample mod OWML.LoadCustomAssets.

ModHelper.Assets lets you load assets at runtime in two different ways: directly and through asset bundles

## Direct import

If you just want some simple stuff added to the game, like a simple 3D object or some audio: put your custom assets in your mod folder, then load them like this:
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

The mod helper also supports loading asset bundles. This allows you to create complex stuff in your own Unity project and import them into OW.

1. Create a Unity project in Unity 2018.1. (Asset Bundles were deprecated after that).
2. Create whatever and make a prefab out of it.
3. Click the prefab and find "Asset Bundle" in the lower right of the inspector.
4. Create a new Asset Bundle: New..., give it a name, like whateverbundle.
5. Install the Asset Bundle Browser: Window, Package Manager, All, Asset Bundle Browser, Install.
6. Open Asset Bundle Browser: Window, Asset Bundle Browser.
7. Build the bundle.
8. Find the bundle files in your project folder, called whateverbundle and whateverbundle.manifest.
9. Copy these files to your mod folder.

Load assets from your asset bundle like this:
~~~~
var assetBundle = ModHelper.Assets.LoadBundle("whateverbundle");
var something = assetBundle.LoadAsset<GameObject>("Whatever");
~~~~

This allows for very complex stuff. [More info](https://docs.unity3d.com/Manual/AssetBundles-Workflow.html).

In both cases it's recommended to load custom assets at the start of the game, then copy/play when needed, like this:
~~~~
var duckCopy = Instantiate(_duck);
_audio.Play();
var somethingCopy = Instantiate(something);
~~~~

# Load and save data

Put a JSON file in your mod folder and load and save it like so:
~~~~
var saveFile = ModHelper.Storage.Load<SaveFile>("savefile.json");
...
ModHelper.Storage.Save(saveFile, "savefile.json");
~~~~

# Manifest

Add a manifest file called manifest.json. Example:

~~~~
{
  "filename": "OWML.EnableDebugMode.dll",
  "author": "Alek",
  "name": "EnableDebugMode",
  "uniqueName": "Alek.EnableDebugMode",
  "version": "0.1",
  "enabled": true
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

## Patch game methods

Modify existing game methods with [Harmony](https://github.com/pardeike/Harmony). The mod helper contains a wrapper for Harmony, making some of the functionality easy to use. See the source code of HarmonyHelper and ModEvents. Here we remove the contents of DebugInputManagers Awake method which makes sure the debug mode isn't disabled:
~~~~
ModHelper.HarmonyHelper.EmptyMethod<DebugInputManager>("Awake");
~~~~

## Store extra info about objects

Unity takes care of comparing MonoBehaviours, so you can have a Dictionary with MonoBehaviours as keys, and whatever extra info as the values:

~~~~
var someBehaviour = GetComponent<SomeBehaviour>();
var dict = new Dictionary<MonoBehaviour>();
dict.Add(someBehaviour, 1337);
var num = dict[someBehaviour];
~~~~