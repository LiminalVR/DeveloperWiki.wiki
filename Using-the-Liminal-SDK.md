<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

The [QuickStart for SDK Integration](https://github.com/LiminalVR/DeveloperWiki/wiki/QuickStart-for-SDK-Integration) guides you through the process of importing the _Liminal SDK_ and setting up your project.

## The Experience Lifecycle

### [ExperienceApp](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.Core.ExperienceApp.html)
* During scene setup a new object named 'ExperienceApp' is created at the root of the scene. This becomes the parent of any existing GameObjects within the scene. 
* If you create any new GameObjects after this process, they should also be parented under the 'ExperienceApp' root object.

### How Initialization Works
When running within the _Liminal App_, an _Experience_ begins with loading the scene from the `.limapp` package. This process is similar to loading a Unity Scene. However the initialization sequence has some key differences.

1. [`Awake()`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html) will be called in sequence on any active GameObjects. At this point the GameObjects have not yet been deserialized and other GameObjects may not yet be active. **Your `Awake()` methods should not depend on serialized data or on other objects being active in the scene (e.g. [`FindObjectOfType()`](https://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html)).**
1. GameObjects are then disabled with a [`SetActive(false)`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.SetActive.html) call
1. [`[Serializable]`](https://docs.unity3d.com/ScriptReference/Serializable.html) classes are now deserialized
1. GameObjects are re-enabled with a [`SetActive(true)`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.SetActive.html) call
1. The [`ExperienceApp.Initializing`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.Core.ExperienceApp.html#Liminal_SDK_Core_ExperienceApp_Initializing) event is fired

### ExperienceApp.Initializing Event
[`ExperienceApp.Initializing`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.Core.ExperienceApp.html#Liminal_SDK_Core_ExperienceApp_Initializing) is raised after the `ExperienceApp` finishes initializing. 

**Important:** If your [`Awake()`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html) function relies on an object being alive in the scene such as [`FindObjectOfType()`](https://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html), then you may experience `null` reference issues when the _Experience_ begins. 

**Solution** : Perform any initialization that depends on serialized data or on other GameObjects in a listener to `ExperienceApp.Initializing`. The event can be subscribed to from `Awake()`:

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
The SDK comes with Demo Scenes which can be located in your project under `Liminal/Examples/`. Each of the scenes showcase different features of the SDK.

## Input

### VRDevice
The [`Liminal.SDK.VR.VRDevice`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.VRDevice.html) class allows developers to track input from VR devices in a similar way to Unity's [Input](https://docs.unity3d.com/ScriptReference/Input.html) class. To monitor the active input device e.g. for button presses, use [`VRDevice.Device.PrimaryInputDevice`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.IVRDevice.html#Liminal_SDK_VR_IVRDevice_PrimaryInputDevice).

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

### VRPointerInputModule : UI Interaction
The _Liminal SDK_ uses a custom input module that allows users to interact with Unity UI elements the same way the mouse does. If it is not working, please ensure that the [`EventSystem`](https://docs.unity3d.com/ScriptReference/EventSystems.EventSystem.html) has a [`VRPointerInputModule`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.EventSystems.VRPointerInputModule.html) component.

### VRPhysicsRaycaster : 3D Interaction  
Pointers use the [`VRPhysicsRaycaster`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.EventSystems.VRPhysicsRaycaster.html) component (found in the scene under `VRAvatar > Auxiliaries`). This allows 3D objects to become interactive in the same way as Unity UI elements by implementing the [`IPointerClickHandler`](https://docs.unity3d.com/ScriptReference/EventSystems.IPointerClickHandler.html) interface.

**Important:** The object must have a 3D collider such as [`MeshCollider`](https://docs.unity3d.com/ScriptReference/MeshCollider.html) or [`BoxCollider`](https://docs.unity3d.com/ScriptReference/BoxCollider.html).

    using UnityEngine;
    using UnityEngine.EventSystems;

    public class CubePointerUpExample : MonoBehaviour, IPointerClickHandler
    {
        public void OnPointerClick(PointerEventData eventData)
        {
            Debug.Log("The object has been clicked");
        }
    }

### Gaze Input
The [`GazeInput`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.Avatars.Extensions.GazeInput.html) component of the `VRAvatar` GameObject allows VR devices without a controller to interact with Unity UI & 3D objects via gaze. You can set the `Hover Duration` field of this component to control how long gaze remains on an object before an event is dispatched. 

The [`GazeInput.ActivationPolicy`](https://liminalvr.github.io/DeveloperWiki/SDK/api/Liminal.SDK.VR.Avatars.Extensions.GazeInput.html#Liminal_SDK_VR_Avatars_Extensions_GazeInput_ActivationPolicy) field defines when gaze input is used. Setting to `Never` disabled gaze input completely, even if no other controller is in use.

### Controller Models

#### To replace the default controller with your own controller: 

1. Locate the controller from `VRAvatar > PrimaryHand > Anchor > Controller`
1. Remove the controller
1. Add your own model on the `Anchor` object

**Important:** If you do not wish a controller to be visible in your _Experience_, remove `VRAvatar > PrimaryHand > Anchor > Controller`

## Building a Limapp Package

To [submit your _Experience_](https://github.com/LiminalVR/DeveloperWiki/wiki/Submitting-Your-Experience) for publication, you will need to compile it into a `.limapp` package file.

**Important:** Open the console log before building your _Experience_. The build process can take a while, so be patient. Once complete, the log will display that the limapp build process was successful.

**Android Limapp:** (for running on device)

> 1. From the menu, select:

	Liminal > Build > Build App (Android)

**Standalone Limapp:** (for running in Unity Editor)

> 1. Switch to the `Standalone Platform` through the [`Build Settings`](https://docs.unity3d.com/Manual/BuildSettings.html)
> 1. From the menu, select:

	Liminal > Build > Build App (Current Platform)

