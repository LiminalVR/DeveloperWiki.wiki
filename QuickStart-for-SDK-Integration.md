<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

The _Liminal Platform_ runs experiences that are packaged using a custom file format called _.limapp_. Importing the _Liminal SDK_ will allow you export you to setup your project and export it as a limapp.

### Step 1: Create a New Project
Open Unity and create a new project. 

<img src="https://github.com/LiminalVR/DeveloperWiki/blob/master/quickstart/images/create_project.jpg" height="250"/>

### Step 2: Setting up your Project for Mobile VR
Apply the following settings:

**Build Settings**
> 1. `Files > Build Settings (Ctrl+Shift+B)`
> 2. Select Android and ensure that you have the Android build module installed.
> 3. Use the `Switch Platform` button to switch to the Android build platform.

**Player Settings**
> 1. `Edit > Project Settings > Player`
> 2. Expand the `XR Settings` panel and check the `Virtual Reality Supported` checkbox.
> 3. Under `Virtual Reality SDKs` add Oculus then Daydream.
<img src="https://github.com/LiminalVR/DeveloperWiki/blob/master/quickstart/images/vrsdk.png" height="80"/>

**Important:** Make sure Oculus SDK is above DayDream on the list, as Unity selects which SDK to use based on the order.

> 4. Expand the `Other Settings` panel and set `Package Name` to anything other than default
    * For example, `com.liminal.sdkexample`
> 5. Set `Minimum API Level` to `Android 7.0 (‘Nougat’)`
<img src="https://github.com/LiminalVR/DeveloperWiki/blob/master/quickstart/images/package_name.png" height="80"/>

<a name="importsdk"></a>
### Step 3: Importing the _Liminal SDK_

The _Liminal SDK_ provides its own copies of the Oculus VR & Gear VR SDKs. Before importing the _Liminal SDK_, check that these SDKs are not already included in your project:
> * OVR (Oculus)
> * GVR (Google VR)

If you have any of the SDKs above: 
> 1. Close Unity
> 2. Delete the SDK files from your project via your file browser. 
> 3. Re-open Unity

**Important:** You must close Unity, otherwise the SDKs will auto-generate again.

It is now safe to import the _Liminal SDK_. 
> 1. If you have a previous version of _Liminal SDK_ installed, remove it be deleting the _Liminal/SDK_ folder from your project.
> 2. `Assets > Import Package > Custom Package...`
> 3. Choose the `LiminalSDK.unitypackage` file (If you have not received this, please [contact _Liminal_](https://github.com/LiminalVR/DeveloperWiki/wiki/Contact-&-Support))
> 4. Select `Open` and the `Import Unity Package` window will appear
> 5. Click the `Import` button at the bottom of the window to import

Enter your Application ID:
> 1. If you have not received an `Application Id`, [contact _Liminal_](https://github.com/LiminalVR/DeveloperWiki/wiki/Contact-&-Support)
> 2. Open the file `Liminal/liminalapp.json/liminalapp.json`
> 3. Fill out the `"id"` field with your assigned id. Leave the `"version"` field set to `"1"` for now.

<img src="https://github.com/LiminalVR/DeveloperWiki/blob/master/quickstart/images/liminalapp.png" height="80"/>

### Step 4: Setup Application Scene
This process will set your scene as the target scene, reconfigure your camera and create an avatar for the player. 

**Important:** The _Liminal SDK_ can only support one Unity scene. 

> 1. Open or create the desired scene and ensure it is saved.
> 2. From the menu, select: 

	Liminal > Setup App Scene

**Important:** The main camera is now the GameObject named `VRAvatar > Head > CenterEye`. Remember to modify existing components and scripts to reference the correct eye and head GameObjects.

<a name="buildlimapp"></a>
### Step 5: Building the Limapp
This process will generate a .limapp file of your scene.

**Important:** Open the console log before building your _Experience_. The build process can take a while, so be patient. Once complete, the log will display that the limapp build process was successful.

**Android Limapp:** (for running on device)

> 1. From the menu, select:

	Liminal > Build > Build App (Android)

**Standalone Limapp:** (for running in Unity Editor)

> 1. Switch to the standalone platform through the [build settings](https://docs.unity3d.com/Manual/BuildSettings.html)
> 1. From the menu, select:

	Liminal > Build > Build App (Current Platform)