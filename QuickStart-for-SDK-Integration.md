<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

The _Liminal Platform_ runs _Experiences_ that are packaged using a custom file format called _.limapp_. Importing the [Liminal SDK](https://drive.google.com/file/d/1_buXWASQ0LY2DT_2kCux5zS-dZz038nf/view?usp=sharing) will allow you to setup your project and export it as a limapp.

### Supported Unity Versions
> Unity 2019.1.10f1

### Step 1: Create a New Project
Open Unity and create a new project. 

<img src="images/create_project.jpg" height="250"/>

### Step 2: Setting up your Project for Mobile VR
Apply the following settings:

**Build Settings**
> 1. `Files > Build Settings (Ctrl+Shift+B)`
> 2. Select Android and ensure that you have the [Android build module](https://docs.unity3d.com/Manual/android-sdksetup.html) installed.
> 3. Use the `Switch Platform` button to switch to the Android build platform.

**Player Settings**
> 1. `Edit > Project Settings > Player`
> 2. Expand the `XR Settings` panel and check the `Virtual Reality Supported` checkbox.
> 3. Under `Virtual Reality SDKs` add Oculus then Daydream.
> 4. Set `Stereo Rendering Method` to Singe Pass (Preview)
<img src="images/vrsdk.png" height="80"/>

**Important:** Make sure Oculus SDK is above DayDream on the list, as Unity selects which SDK to use based on the order.

> 4. Expand the `Other Settings` panel and set `Package Name` to anything other than default
    * For example, `com.liminal.sdkexample`
> 5. Set `Minimum API Level` to `Android 7.0 (‘Nougat’)`
<img src="images/package_name.png" height="80"/>

### Step 3: Setting Up

The _Liminal SDK_ provides its own copies of the Oculus VR & Gear VR SDKs. Before importing the _Liminal SDK_, check that these SDKs are not already included in your project:

> - OVR (Oculus)
> - GVR (Google VR)
> - Liminal

If you have any of the SDKs above: 

> 1. Close Unity
> 2. Delete the SDK files from your project via your file browser. 

**Important:** You must close Unity, otherwise the SDKs will auto-generate again.

### Setup Git
> - If you do not have Git installed, Download Git https://git-scm.com/downloads
> - Once git has been installed, locate cmd/git.exe, copy the path to just cmd
> - Add the path to cmd to your Environment Variables. (Press Window, Search Environment Variables) 

<a name="importsdk"></a>
### Step 4: Importing the _Liminal SDK_

The Liminal SDK uses Unity Package Manager.

> 1. Locate YourProjectName/Packages/manifest.json
> 2. Include Liminal SDK by adding the package name and git path. At the top, add `"com.liminal.sdk": "https://github.com/LiminalVR/Liminal-SDK-Unity-Package.git",`
> 3. Open the Unity Project and the Liminal SDK will automatically be imported.
> 4. Player Settings > Scripting Runtime Version `.NET 4.x Equivalent`
> 5. Open Windows > Unity Package Manager and import Oculus (Android)

#### Updating the SDK

**Resolving**: This process may take a bit of time as it is downloading the package from git.

From Unity Editor toolbars:

> `Liminal > Update Package`

### Step 5: Setup Application Scene
This process will set your scene as the target scene, reconfigure your camera and create an avatar for the player. 

**Important:** The _Liminal SDK_ can only support one Unity scene. 

> 1. Open or create the desired scene and ensure it is saved.
> 2. From the menu, select: 

	Liminal > BuildWindow > Setup App Scene

**Important:** The main camera is now the GameObject named `VRAvatar > Head > CenterEye`. Remember to modify existing components and scripts to reference the correct eye and head GameObjects.

<a name="buildlimapp"></a>
### Step 5: Building the Limapp
This process will generate a .limapp file of your scene.

**Important:** Open the console log before building your _Experience_. The build process can take a while, so be patient. Once complete, the log will display that the limapp build process was successful.

From the Liminal Build Window:
> 1. Select the platform
> 2. Click Build.

**Important** If you not on the Platform you selected, all assets will have to be imported again to the platform, so this process will take a long time. It is advised to build for your current platform.

### Quick Recommendation
Unity Package Manager prefabs cannot be modified we highly recommend creating a prefab with our VRAvatar prefab to maintain the link as well as have your own custom changes.