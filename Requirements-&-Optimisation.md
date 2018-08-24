# Requirements

## Supported Unity and .NET Versions
* The only version of Unity we currently support is [2017.2.0p4](https://unity3d.com/unity/qa/patch-releases/2017.2.0p4)
* The only [Scripting Runtime](https://docs.unity3d.com/Manual/ScriptingRuntimeUpgrade.html) we currently support is _.NET 3.5_ running on _Mono_ as the Scripting Backend.

## Single Scene
* _Experiences_ should consist of a single Unity scene. 
* Only this scene will be included in the _.limapp_ package and attempting to load other scenes from your Unity project will not succeed.

## Calls You Cannot Make
Do not call at any time:
* [`Application.Quit()`](https://docs.unity3d.com/ScriptReference/Application.Quit.html)
* [`SceneManager.LoadScene()`](https://docs.unity3d.com/ScriptReference/SceneManagement.SceneManager.LoadScene.html)
* Any that require a network connection.


## Framerate
* _Experiences_ must maintain a **minimum** framerate of at least **60fps** on all supported devices, in line with requirements for the GearVR and Google Daydream platforms.
* Do not make your _Experience_ framerate dependent, as [`Application.targetFrameRate`](https://docs.unity3d.com/ScriptReference/Application-targetFrameRate.html) does not work in VR. Build you _Experience_ to be independent of framerate.

## Graphics
* _Experiences_ must support [Single Pass Rendering](https://docs.unity3d.com/Manual/SinglePassStereoRendering.html). Ensure that  
  `Edit > Project Settings > Player > Android > XR Settings > Stereo Rendering Method` is set to `Single Pass (Preview)`

## Sound
* Ensure your sound files have been normalised. This will assist your sound levels in being similar to those within the platform.

## Controllers
* While your _Experience_ is running, users can press the back button to exit the experience and return to the _Liminal App_. This is handled automatically by the _Liminal SDK_. Your _Experience_ should therefore not attempt to respond to [`VRButton.Back`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.Input.VRButton.html#Liminal_SDK_VR_Input_VRButton_Back).
* The _Liminal App_ and _Liminal SDK_ support all input devices commonly in use across the supported VR platforms, including GearVR headsets that don't have a separate handheld controller. Your experience should be designed to work well for users with and without a handheld controller.
* Not all controllers feature all of the input methods available through the _Liminal SDK_. Your experience should be designed to work well using just the buttons shared by all input devices. These are:
  * [`VRButton.One`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.Input.VRButton.html#Liminal_SDK_VR_Input_VRButton_One)
  * The D-Pad buttons: [`VRButton.DPadUp`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.Input.VRButton.html#Liminal_SDK_VR_Input_VRButton_DPadUp), [`VRButton.DPadDown`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.Input.VRButton.html#Liminal_SDK_VR_Input_VRButton_DPadDown), [`VRButton.DPadLeft`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.Input.VRButton.html#Liminal_SDK_VR_Input_VRButton_DPadLeft) & [`VRButton.DPadRight`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.Input.VRButton.html#Liminal_SDK_VR_Input_VRButton_DPadRight)
* Other [VRButton](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.Input.VRButton.html) values such as [`VRButton.Trigger`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.Input.VRButton.html#Liminal_SDK_VR_Input_VRButton_Trigger) and [`VRButton.Touch`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.Input.VRButton.html#Liminal_SDK_VR_Input_VRButton_Touch) can be used for non-essential functionality.

## VRAvatar
Be careful when using the VRAvatar, as moving the incorrect components can result in the components losing their synchronization with one another.
### Musts
* `Head` rotation must be `(0,0,0)`
* `Eyes` rotation and position must be `(0,0,0)`
### Moving Player
* To move the player, move `VRAvatar`
### Adjust Height
* To adjust the height of the player, move the `VRAvatar` or the `Head` (Y-Axis only)
### Player-Facing Direction
* Never adjust the `Head` rotation. Instead, adjust the `VRAvatar` rotation to alter the player's facing direction. This is due to the controller needing to also face the same direction as the player.

## Ending Your _Experience_
* To end your _Experience_
  1. Add `using Liminal.SDK.Core;`
  2. Then call `ExperienceApp.End();` to end your _Experience_

### Liminal ScreenFader
* We highly encourage all users to have some form of screen transition for the end of their _Experience_.
* _Liminal_ supplies a screen fader with the _Liminal SDK_. This can be easily called from within your scripts.
* To fade out at the end of your _Experience_:
  1. Add `using Liminal.Core.Fader;`
  2. Then call-

      `var fader = ScreenFader.Instance;`

      `fader.FadeTo(Color fadeColor, float fadeDuration);`

## Avoid / Do Not Use
### Programming Language
* _Liminal SDK_ is intended for use with C# scripts. Scripts written in UnityScript/JavaScript and Boo are not supported.

### Global State
* Do not change Unity's global state from within your scripts
* For example, [`Time.timeScale`](https://docs.unity3d.com/ScriptReference/Time-timeScale.html). It should always be left at the default value of 1.
* Other examples include [`QualitySettings`](https://docs.unity3d.com/ScriptReference/QualitySettings.html), [`Graphics`](https://docs.unity3d.com/ScriptReference/Graphics.html) etc.

### Tags & Layers
* Do not use [tags](https://docs.unity3d.com/Manual/Tags.html) unless they are assigned at runtime.
* It is not recommended to rely on [layers](https://docs.unity3d.com/Manual/Layers.html), as layers other than the deault ones are not carried through in a `limapp` and will returns null references. If you use layers, make sure to refer to their number and not their string name.

### Unsupported Plugins
* Plugins can be used as normal, but imported scripts must comply with these requirements in the same way as your own scripts. 
* When choosing whether to use a plugin, review its code as well as its terms and conditions carefully.

#### Licensing
* We discourage using licensed plugins.

#### Known Incompatibility
* `Curvy`
* `Postprocessing`

### [Serializable] Classes
* These classes need to have a constructor without an argument if they use constructors.
* Data may be lost during instantiation if the object is not in the scene.
* [`[Serializable]`](https://docs.unity3d.com/ScriptReference/Serializable.html) classes that reference a scriptable object need the scriptable object to have the [`[PreferBinarySerialization]`](https://docs.unity3d.com/ScriptReference/PreferBinarySerialization.html) attribute

<a name="methodsrequirement"></a>
### Methods

#### Unsupported 
* Do not use a method with a default parameter that references `UnityEngine`
  * e.g. `void MyMethod(Space space = Space.Self);`

#### Supported
* Methods without default parameters can reference `UnityEngine` types as normal
    * e.g. `void MyMethod(Space space);`

### Static Variables
* These will be initialised the first time the _Experience_ is loaded, but not necessarily before each time it is run. 
* If the _Experience_ depends on static variables, ensure these are correctly initialized.
  * For example, a listener for the `ExperienceApp.Initialize` event

### DontDestroyOnLoad
* Do not call [`DontDestroyOnLoad()`](https://docs.unity3d.com/ScriptReference/Object.DontDestroyOnLoad.html) anywhere within your scripts.

## Ownership Rights
You must own the rights to all the content within your submitted _Experience_ or they must comply with the conditions of the original content owner.

### Some things to consider. Are you using…
* Copyrighted music
* Logos or direct references to brands
* 3D models and assets must comply with re-use for commercial purpose

# Recommendations

## Project Settings
We recommend for you to use the same [`Project Settings`](https://docs.unity3d.com/Manual/comp-ManagerGroup.html) as our platform during internal testing to best replicate the final published `limapp`. Not doing so may result in performance or visual differences when the `limapp` is published.

> [Project Settings Image](https://drive.google.com/open?id=1WPsjIDkVnUG_qcnG5HGQdv9PG-E64e5Y)

**Alternatively, you can import out Project Settings and save some time.**
> [Project Settings Files](https://drive.google.com/file/d/1L-niOtSX99G67HpxI7tHz8Wv_YNqaPz7/view?usp=sharing)

## Optimization
**[Everything You Need to Know to Develop for Oculus Go](https://developer.oculus.com/blog/everything-you-need-to-know-to-develop-for-oculus-go/)** _by Oculus_ (20th April 2018)

**[Squeezing Performance out of your Unity Gear VR Game](https://developer.oculus.com/blog/squeezing-performance-out-of-your-unity-gear-vr-game/)** _by Oculus_ (12th May 2015))

**[Unity: Android Optimisation Guide](https://medium.com/ironequal/android-optimization-with-unity-3504b34f00b0)** _by IronEqual_ (18th August 2017)