<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

The [QuickStart for SDK Integration](https://github.com/LiminalVR/DeveloperWiki/wiki/QuickStart-for-SDK-Integration) guides you through the process of importing the _Liminal SDK_ and setting up your project

## ['ExperienceApp'](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.Core.ExperienceApp.html)
During scene setup a new object named 'ExperienceApp' was placed at the root of the scene, becoming the parent of any existing GameObjects. Any new GameObjects you create should also be created under this root object.

## The Experience Lifecycle
When running within the _Liminal App_, an _Experience_ begins with loading the scene from the `.limapp` package. This process is similar to loading a Unity Scene. However the initialization sequence has some important differences.

1. ['Awake()'](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html) will be called in sequence on any active GameObjects. At this point the GameObjects have not yet been deserialized and other GameObjects may not yet be active. **Your `Awake()` methods should not depend on serialized data, or on other objects being active in the scene (e.g. [`FindObjectOfType()`](https://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html)). **
1. GameObjects are then disabled with a ['SetActive(false)'](https://docs.unity3d.com/ScriptReference/MonoBehaviour.SetActive.html) call
1. [`[Serializable]`](https://docs.unity3d.com/ScriptReference/Serializable.html) classes are now deserialized
1. GameObjects are reenabled with a ['SetActive(true)'](https://docs.unity3d.com/ScriptReference/MonoBehaviour.SetActive.html) call
1. The [`ExperienceApp.Initializing`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.Core.ExperienceApp.html#Liminal_SDK_Core_ExperienceApp_Initializing) event is fired

## ExperienceApp.Initializing Event
`ExperienceApp.Initializing` event is raised when `ExperienceApp` begin initializing. 

**Important:** If your [`Awake`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html) function relies on an object being alive in the scene such as [`FindObjectOfType`](https://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html), then you may experience `null references` on our platform when the _Experience_ begins. 

**Solution** : Run your [`Awake`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html) block of code during the initialization phase.

The `Initializing` event can be subscribed to by:

    using Liminal.SDK.Core;
    using UnityEngine;

    public class ExampleScript : MonoBehaviour
    {
        private void Awake()
        {
            ExperienceApp.Initializing += Init;
        }

        private void Init()
        {
            //Initialize my class
        }
    }

## Demo Scenes
The SDK comes with Demo Scenes which can be located in your project under `Liminal\Examples\`. Each of the scenes showcase different features of the SDK.

## Building a Limapp

This process will generate a `.limapp` file of your project for the platform to run.

**Important:** Open the console log before building your _Experience_. The build process can take a while, so be patient. Once complete, the log will display that the limapp build process was successful.

**Android Limapp:** (for running on device)

> 1. From the menu, select:

	Liminal > Build > Build App (Android)

**Standalone Limapp:** (for running in Unity Editor)

> 1. Switch to the `Standalone Platform` through the [`Build Settings`](https://docs.unity3d.com/Manual/BuildSettings.html)
> 1. From the menu, select:

	Liminal > Build > Build App (Current Platform)

> [insert image]

## VR Device Input
The `Liminal.SDK.VR.Input` class allows developers to track input from VR devices the same way as Unity [Input](https://docs.unity3d.com/ScriptReference/Input.html) class.

    using Liminal.SDK.VR;
    using Liminal.SDK.VR.Input;
    using UnityEngine;

    public class VRInputExample : MonoBehaviour
    {
        private void Update()
        {
            //Get the primaryInput
            var primaryInput = VRDevice.Device.PrimaryInputDevice;

            if (primaryInput.GetButtonUp(VRButton.One))
            {
                //Trigger has been pressed and released
            }
        }
    }

## VR Pointer Input Module : Unity UI Interaction
Our custom input module allows users to interact with Unity UI elements the same way the mouse does. 
If it is not working for you, please ensure that the [`EventSystem`](https://docs.unity3d.com/ScriptReference/EventSystems.EventSystem.html) object has a `VRPointerInputModule` component attached to it.

## VR Physics Raycaster : 3D Interaction  
The `VRPhysicsRaycaster` component inside `VRAvatar > Auxiliaries` allows 3D objects to be interactive the same way as Unity UI elements by implementing the [`IPointerClickHandler`](https://docs.unity3d.com/ScriptReference/EventSystems.IPointerClickHandler.html) interface.

**Important:** The object must have a 3D Collider.

    using UnityEngine;
    using UnityEngine.EventSystems;

    public class CubePointerUpExample : MonoBehaviour, IPointerClickHandler
    {
        public void OnPointerClick(PointerEventData eventData)
        {
            //This object has been clicked on
        }
    }

## Gaze Input
The `GazeInput` component on `VRAvatar` allows VR devices without a controller to interact with Unity UI & 3D objects via gaze. You can set the `activation duration` and the `activation policy`. 

**Important:** If you are not using any gaze functionality in your _Experience_, please set the gaze input `activation policy` to `never` to avoid an active gaze pointer. 

## Controller Visuals

#### To replace the default controller with your own controller: 

> 1. Locate the controller from `VRAvatar > PrimaryHand > Anchor > Controller`
> 2. Remove the controller
> 3. Add your own model on the `Anchor` object

**Important:** If you are not using a controller in your _Experience_, please remove it to prevent it appearing. 


