The Liminal Platform run applications using a file type called limapp. Importing the Liminal SDK will allow you export your project as a limapp.

### Step 1: Create a new project
Open Unity and create a new project. 

<img src="https://github.com/LiminalVR/DeveloperWiki/blob/master/quickstart/images/create_project.jpg" height="300"/>

### Step 2: Setting up your project settings for android development

**Open Build Settings and do the following:**
> 1. Select Android and ensure that you have the android build module installed.
> 2. Switch to android platform by clicking switch platform.

**Open Player Settings and do the following:**
> 1. Enable Virtual Reality supported.
> 2. Under Virtual Reality SDKs add Oculus & Daydream.
<img src="https://github.com/LiminalVR/DeveloperWiki/blob/master/quickstart/images/vrsdk.png" height="80"/>

**Important:** Make sure Oculus SDK is on top of DayDream as Unity decide which SDK to use based on the order.

**Inside Player Settings under Other Settings:**
> 1. Set the package name to anything other than default, for example: com.liminal.sdkexample.
> 2. Set the minimum api level to Android 7.0 (‘Nougat’) (Or the latest one)
<img src="https://github.com/LiminalVR/DeveloperWiki/blob/master/quickstart/images/package_name.png" height="80"/>

<a name="importsdk"></a>
### Step 3: Importing the SDK

Before you import the SDK, inspect your project and see if you have the follow SDKs: 
> * OVR (Oculus).
> * GVR (Google).

If you have any of the SDKs above, close Unity and delete them from your project via explorer. You must close Unity otherwise the SDKs will regenerate. Liminal SDK will contain OVR & GVR SDKs.

Choose menu Assets->Import Package->Custom Package and locate the package or drag and drop the package into your project.
> * Open liminalapp.json from Liminal/liminalapp.json
> * Fill out the id and version field with your assigned id. 
<img src="https://github.com/LiminalVR/DeveloperWiki/blob/master/quickstart/images/liminalapp.png" height="80"/>

### Step 4: Setup Application Scene
This process will set your scene as the main scene, reconfigure your camera and create an avatar for the player. 
> 1. Create a new scene and make sure to save it. If you already have a scene, open that scene.
> 2. From the menu, run: 

	Liminal > Setup App Scene

<img src="https://github.com/LiminalVR/DeveloperWiki/blob/master/quickstart/images/setup_app_scene.png" height="80"/>

**Important:** The eye is now the gameobject "CenterEye" under the gameobject "Head". Remember to modify your components and scripts to reference the correct eye and head.

<a name="buildlimapp"></a>
### Step 5: Building the Limapp

**Android Limapp:**
<br>

> 1. From the menu, run:

	Liminal > Build > Build App (Android)

<img src="https://github.com/LiminalVR/DeveloperWiki/blob/master/quickstart/images/build_app_android.png" height="80"/>


**Standalone Limapp:**
<br>

> 1. Switch to the standalone platform through the build settings
> 2. From the menu, run:

	Liminal > Build > Build App (Current Platform)

<img src="https://github.com/LiminalVR/DeveloperWiki/blob/master/quickstart/images/build_app_standalone.png" height="80"/>


**Important:** Check the console log to confirm that the limapp build process was successful.