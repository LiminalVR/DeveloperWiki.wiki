# QuickStart for SDK Integration
The Liminal Platform need your project to be compressed into a .limapp file in order for us to run it on our platform. The SDK integration will allow you to create limapps.

### Step 1: Create a new project
Open Unity and create a new project 
> [Insert new project image]

### Step 2: Setting up your project settings for android development
_(Chances are this will be removed)_
<br></br> Open build settings and do the follow:

1. Select Android and ensure that you have the android build module installed
2. Switch to android platform by clicking switch platform 
> [Insert new project image]

Open Player Settings and do the following:
1. Enable Virtual Reality supported
2. Under Virtual Reality SDKs add Oculus & Daydream.
> [Insert new project image]

Make sure Oculus SDK is on top of DayDream as Unity decide which SDK to use based on the order.

Inside Player Settings under Other Settings:
1. Set the package name to anything other than default, for example: com.liminal.sdkexample
2. Set the minimum api level to Android 7.0 (‘Nougat’) (Or the latest one
> [Insert new project image]

### Step 3: Importing the SDK

Before you import the SDK, inspect your project and see if you have the follow SDKs: 
* OVR (Oculus)
* GVR (Google) 

If you have any of the SDKs above, close Unity and delete them from your project via explorer. You must close Unity otherwise the SDKs will regenerate. Liminal SDK will contain OVR & GVR SDKs.

[Download Liminal SDK](www.liminalvr.com) 
<br> </br>

Choose menu Assets->Import Package->Custom Package and locate the package or drag and drop the package into your project.



