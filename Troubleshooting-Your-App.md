# Troubleshooting

## Platform App

* Cannot load app bundle locally
  * The path must not have space (we can probably fix it later on)
* Crashing upon unloading experience bundle
  * Failure to deserialize animation curves inside a serializable class on Instantiated objects Below are some found ways to fix the error.
    * Make it private and add the [NonSerialized] attribute on the field
    * Either create a reference to an animation curve elsewhere or put it in a normal class.

## Building LimApp

* AssetBundle not set / Input Error:
  * If this error appears, make sure your experience app is configured properly.
* Unable to build specific scenes
  * Go to the scene you want to build
  * Liminal -> Build -> Setup App Scene
  * If you've already have it set up, it will just pick it and won't mess up your scene set up, but make sure you create a backup the first time! There is a chance it may re-organise your scene structure.


* AssemblyResolutionException: Failed to resolve assembly: 'UnityEngine.CoreModule, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null'
  * This basically means it did not add UnityEngine.dll
  * Most likely it is caused by a method with a self-defining parameter that uses UnityEngine at runtime to generate itself. 
    * Such as:
      * void Method(Space space = Space.Self);
    * However, you can use
      * void Method(Space space);


ReflectionTypeLoadException: The classes in the module cannot be loaded:
Newer version of C#.
Issues with Assembly/Plugins/.DLL, Liminal -> Build -> List Included Assembly
