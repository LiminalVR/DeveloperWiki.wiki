<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

## Errors Running Your _Experience_ as a .limapp Package

* Crash on unloading
  * This may be due to a failure to deserialize [`AnimationCurves`](https://docs.unity3d.com/ScriptReference/AnimationCurve.html) inside a [`[Serializable]`](https://docs.unity3d.com/ScriptReference/Serializable.html) class on instantiated objects. Workarounds include:
    * Make the field `private` and add the [`[NonSerialized]`](https://docs.unity3d.com/ScriptReference/NonSerialized.html) attribute
    * Move the reference into a component that doesn't use [`[Serializable]`](https://docs.unity3d.com/ScriptReference/Serializable.html)
    * Create the reference at runtime

* Wrong or empty scene shown instead of Experience scene
  * This is normally due to more than one scene being marked for inclusion. Open the Experience scene in Unity then select `Liminal -> Build -> Setup App Scene`
    * This option may modify your scene structure, ensure you have a backup

## .limapp Build Errors

* `AssetBundle not set / Input Error:`
  * If this error appears, make sure your _Experience_ app is configured properly. 
  * Try running `Liminal -> Build -> Setup App Scene`.
* Unable to build specific scenes
  * Open the scene you want to build and select `Liminal -> Build -> Setup App Scene`
    * This option may modify your scene structure, ensure you have a backup

* `AssemblyResolutionException: Failed to resolve assembly: 'UnityEngine.CoreModule, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null'`
  * This is a result of `UnityEngine.dll` not being included in the `.limapp` package. See [method requirements](https://github.com/LiminalVR/DeveloperWiki/wiki/Requirements-&-Optimisation#methods) for more details. 

* `Cannot mark assets and scenes in one AssetBundle. AssetBundle name is "appscene".`
  * A folder containing the specific script has been marked as an AssetBundle.

* `ReflectionTypeLoadException: The classes in the module cannot be loaded:`
  * The limapp was built with an unsupported version of C#. We currently only support `Scripting Runtime version (.NET 3.5)`. We do not support `.NET 4.6`.
  * A .DLL in the Experience project (for example included in a plugin) may be using `.NET 4.6` which _Liminal Platform_ does not support.

* For general issues involving `Assemblies/.DLLs`, the `Liminal -> Build -> List Included Assembly` tool provides a way to see which Assemblies will be included in the `.limapp`.

## Initialisation

* [`FindObjectsOfType()`](https://docs.unity3d.com/ScriptReference/Object.FindObjectsOfType.html) may not work as expected when called from [`MonoBehaviour.Awake`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html). 
  When the _Liminal App_ runs an _Experience_, GameObjects are disabled at the start of scene intialisation. `FindObjectOfType()` may therefore fail to include objects that have yet to be re-enabled.

* Instantiation with `null`
  * If your object has any [`[Serializable]`](https://docs.unity3d.com/ScriptReference/Serializable.html) classes on the instantiated object, a quick fix may be to reference it from the scene instead of project. This seems to fix `null` issues.