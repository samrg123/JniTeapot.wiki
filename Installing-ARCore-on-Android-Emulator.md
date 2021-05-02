# Installing ARCore on Android Emulator

<br>

**Table of contents:**
---
> 1. [Setting up an AVD](#avd)  
> 1.1 [Creating a Virtual Device](#avdDevice)  
> 1.2 [Configuring the Virtual Device](#avdConfigure)  
>
> 2. [Installing ARCore](#install)
>
> 3. [Launching JniTeapot](#launch)
>
> 4. [References](#references)

<br>

---

<a name="avd"></a>
## Section 1: Setting up an AVD
In this section we will create a Android Virtual Device and configure it to be compatible with ARCore v1.19.0.

<br>

<a name="avdDevice"></a>
### 2.1 Creating a Virtual Device

To create an Android Virtual Device (AVD) click on the AVD dropdown menu in Android Studio and select "Open AVD Manager":

![](resources/InstallingArCoreOnAndroidEmulator/avdOpen.png)

<br>

Next select "Create Virtual Device" on the bottom of the popup:

![](resources/InstallingArCoreOnAndroidEmulator/avdCreateVirtualDevice.png)

<br>

Select "Pixel 3a" from the list of available devices and click "Next":

![](resources/InstallingArCoreOnAndroidEmulator/avdPixel3a.png)

<br>

<a name="avdConfigure"></a>
### 2.2 Configuring the Virtual Device

You should now be prompted to select a system image to use with the device. As of writing this the only configuration compatible with ARCore is an x86 image of Android Q (API 29) with Google APIs installed.

<br>

Click on "x86 Images" tab on the top of the screen, select the Android Q API 29 x86 image with Google APIs and click "Next":

![](resources/InstallingArCoreOnAndroidEmulator/avdApi29.png)

<br>

> **Note:** It is important to emphasize that ARCore will NOT work with if a "Google Play" image is used. Make sure you select the "Google APIs" image when configuring the AVD.

<br>

To use ARCore with an AVD its back camera must be configured to use a VirtualScene. To ensure this is the case click on "Show Advanced Settings":

![](resources/InstallingArCoreOnAndroidEmulator/avdAdvancedSettings.png)

<br>

Select "VirtualScene" from the back camera dropdown and click "Finish":

![](resources/InstallingArCoreOnAndroidEmulator/avdVirtualCamera.png)

<br>

<br>

---

<br>

<a name="install"></a>
## Section 2: Installing ARCore
Congratulations! You've just finished setting up an AVD for ARCore. Now all thats left to do is to install ARCore on it.

<br>

You can find a copy of the ARCore apk under the `'JniTeapot/app/src/cpp/arcore1.19.0'` folder or download a copy of it [here](resources/InstallingArCoreOnAndroidEmulator/Google_Play_Services_for_AR_1.19.0_x86_for_emulator.apk) or directly from [Google](https://github.com/google-ar/arcore-android-sdk/releases/download/v1.19.0/Google_Play_Services_for_AR_1.19.0_x86_for_emulator.apk):


![](resources/InstallingArCoreOnAndroidEmulator/studioArCorePath.png)

<br>

To install ARCore on the AVD, first launch the device by double clicking on it from the AVD Manager:

![](resources/InstallingArCoreOnAndroidEmulator/avdLaunch.png)

<br>

Then open the Terminal window in Android Studio by clicking on the "Terminal" tab at the bottom of the screen:

![](resources/InstallingArCoreOnAndroidEmulator/terminalOpen.png)

<br>

Type in or copy the following command making sure to fill in the appropriet path to the ARCore apk: 
```bash
adb install "[PATH TO ARCORE]"
```

![](resources/InstallingArCoreOnAndroidEmulator/terminalInstall.png)

<br>

Hit Enter and if everything goes well you should be greeted with the following message:

![](resources/InstallingArCoreOnAndroidEmulator/terminalSuccess.png)

<br>

And There you have it! You've successfully installed ARCore on the AVD!

<br>

---

<br>

<a name="launch"></a>
## Section 3: Launching JniTeapot

To test whether or not ARCore is working you can try launching the JniTeapot project. To do this make sure you AVD is selected in the AVD dropdown:

![](resources/InstallingArCoreOnAndroidEmulator/studioSelectAvd.png)

<br>

And click on the "Run" button located at the top of the screen:

![](resources/InstallingArCoreOnAndroidEmulator/studioRunApp.png)

<br>

The first time you run JniTeapot you will be asked to allow access to the Camera. Go ahead and click "Allow":

![](resources/InstallingArCoreOnAndroidEmulator/deviceAllowCamera.png)

<br>

And Viola! If ARCore is the AVD is setup correctly and ARCore is installed you should be greeted with a sphere floating in the middle of the virtualScene:

![](resources/InstallingArCoreOnAndroidEmulator/deviceRunning.png)

<br>

---

<br>

<a name="references"></a>
## Section 4: References
- You can find a the Google wiki used for this guide [here](https://github.com/google-ar/arcore-android-sdk/releases/tag/v1.19.0)
- For the latest version of ARCore for Android Emulator and information about how to install click [here](https://github.com/google-ar/arcore-android-sdk/releases)

<br>