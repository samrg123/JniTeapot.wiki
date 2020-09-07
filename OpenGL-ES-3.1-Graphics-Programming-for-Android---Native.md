# OpenGL ES 3.1 Graphics Programming for Android - Native

![](androidGraphics/jni/resources/emptyProject.JPG)


<br>

**Table of contents:**
---
> 1. [Overview of JNI](#overview)  
> 2. [Setting up a JNI Build System](#setupBuild)  
>       2.1 [Installing Android Studio](#installAndroidStudio)  
>       2.2 [Installing the Android NDK](#installNDK)  
>       2.3 [Setting up CMake](#setupCMake)  
>       2.4 [Setting up Gradle](#setupGradle)  
>         
> 3. [Setting up a Native Android App - IN PROGRESS!!!](#setupApp)  
>       3.1 [Setting up the Manifest files](#setupManifest)  
> 
> 4. [Initializing OpenGl ES 3.1](#initGles)  
>       4.1 [Creating an EGL Context](#ceateEGLContext)  


<br>

---

<br>

<a name="overview"></a>
## Overview of JNI:
The Java programming language is designed to be platform independent. Java achieves this by compiling code down to an intermediate machine code language called *Byte Code*. This byte code is then translated or recompiled into native machine code at runtime via a platform specific JVM (Java Virtual Machine)<sup>*</sup>. While there's been many improvements to JVM over the years, translating Byte Code at runtime is inherently slower than executing native machine code directly. Similarly, the platform independence of Java masks platform specific features effectively limiting the range of Java programs. To counteract these issues the Java language has defined a standard interface which allows JVM's to execute native machine code that comes bundled with a Java program. This interface is called the JNI(Java Native Interface).

<small><sup>*</sup> Android breaks the Java convention by compiling Byte Code into native code during app installation. This one time translation is performed by the Android Runtime (ART) which takes the place of the JVM and serves as a debugging and memory manager layer during the apps execution.</small>

<br>

<a name="setupBuild"></a>
## Setting up a JNI Build System:
In this section we'll incorporate a [CMake](https://en.wikipedia.org/wiki/CMake) build system into Android Studio that will compile native C++ code using the [Clang](https://en.wikipedia.org/wiki/Clang) compiler. 

<br>

<a name="installAndroidStudio"></a>
### Installing Android Studio
Install and setup [Android Studio](https://developer.android.com/studio). After the setup is complete create a new project with `'No Activity'`:
![](resources/images/jniGraphics/emptyProject.JPG)

<br>

Name it `JniDemo` and click `Finish`:
![](resources/images/jniGraphics/projectName.JPG)

<br>

<a name="installNDK"></a>
### Installing the Android NDK
Next we'll need to download the Android Native Development Kit (NDK). The NDK includes a variety of tools such as the Clang compiler that will help us build and debug native Android Apps.

<br>

To download the NDK navigate to `File->Settings->Appearance & Behavior->System settings->Android SDK` and click on the `'SDK Tools'`:
![](resources/images/jniGraphics/sdkTools.JPG)

<br>

Click on `'Show Package Details'` in the lower right and check the latest boxes for `'NDK (Side by Side)'` and `'Cmake'`. Make note of the ndk version (you can copy the Version field) as we'll need it later. In my case the version is `'21.3.6528147'`:
![](resources/images/jniGraphics/ndkPackages.JPG)

Click `Apply` and follow the installation instructions (This may take a while depending on your internet connection)

> Note: if you have an intel processor you may also want to check `'Intel x86 Emulator Accelerator (HAXM installer)'` which will speed up the android emulator emulator.

<br>

<a name="setupCMake"></a>
### Setting up CMake
Now that we've installed CMake and the and Android NDK its time to set up a `CMakeLists.txt` build file. This file will instruct CMake what files are included in our native code and how to compile them.

<br>

First Select `'Project Files'` view in the project sidebar:
![](resources/images/jniGraphics/projectFilesView.JPG) 

<br>

Then navigate to `app/src/main` and create a new directory called `cpp`: 
![](resources/images/jniGraphics/createCppDir.JPG)

<br>

Create a new file in the `cpp` directory called `CMakeLists.txt`:
![](resources/images/jniGraphics/createCppFile.JPG) 

<br>

Modify `CMakeLists.txt` to look like the following:
```Cmake
# setup C and C++ cmake project
cmake_minimum_required(VERSION 3.4.1)
project(JniDemo LANGUAGES C CXX)

# set up common compile options
set(CMAKE_CXX_FLAGS  "${CMAKE_CXX_FLAGS} -Wall -std=c++2a -fno-exceptions -fno-rtti -fdeclspec -debug")

# build app library
set(SOURCES JniDemo.cpp)
add_library(${PROJECT_NAME} SHARED ${SOURCES})
set_target_properties(${PROJECT_NAME}
    PROPERTIES
        OUTPUT_NAME ${PROJECT_NAME}
)

## link app library
target_link_libraries(
    ${PROJECT_NAME}
    log     # link android log library
    android # android jni internals
    EGL     # EGL library
    GLESv3  # GL3.x library
)
```
> Note: `JniDemo.cpp` will include the source code for our native app. We haven't created it yet. 

> Note: We've linked our source code with a lot of libraries. these libraries take the form of `lib[NAME].so` so linking to `'log'` actually links to `'liblog.so'` which is the library for `'<android/log.h>'`. We will uses these libraries in the source code later, but I've decided to link them in this step for conciseness.

<br>

<a name="setupGradle"></a>
### Setting up Gradle
The last thing we need to do is inform Android Studio to use our `CMakeLists.txt` file in the build processes. Android Studio uses [Gradle](https://en.wikipedia.org/wiki/Gradle) to automate the apk build system. So we'll modify its configuration file to include our Cmake file. 

> Note: Gradle also handles apk build configurations properties that were previously handled in the `AndroidManifet.xml` file such as minimum and target API version. 

<br>

First make sure that you are using the most recent version of Gradle. Go to `File->Project Structure->Project`, select `'Gradle Version 6.6.1'`, and click apply:
![](resources/images/jniGraphics/gradleVersion.JPG)

<br>

Next, modify the `'app/build.gradle'` file to look like the following: 
```Gradle
apply plugin: 'com.android.application'

android {
    compileSdkVersion 30
    buildToolsVersion "30.0.2"

    defaultConfig {
        applicationId "com.eecs487.jnidemo"
        minSdkVersion 21 // Note: gles 3.1 requires sdk 21+, gles 3.2/vulkan 1.0 requires 24+, vulkan 1.1 requires 28+, egl 1.5 implemented in 29
        targetSdkVersion 30
        versionCode 1
        versionName "1.0"

        ndkVersion '21.3.6528147' // Note: make sure this matches your ndk version number from installing the NDK
        externalNativeBuild {
            cmake {
                version '3.10.2'
                file 'src/main/cpp/CMakeLists.txt'

                arguments   "-DANDROID_TOOLCHAIN=clang",
                            "-DANDROID_STL=c++_static" //Compile libc++ into the binary to avoid compatibility issues
            }
        }
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }

    // Use the latest version of java
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

dependencies {
    implementation fileTree(dir: "libs", include: ["*.jar"])
}
```
> Note: There are two build.gradle file: `app/build.gradle` and `build.gradle`. You must modify `app/build.gradle`, it should look similar to the code above.

<br>

Once modified you must resync Gradle with the current project. There should be a drop down notification prompting you to click *`sync now`*. Alternatively you can click on the picture of the elephant in the upper right toolbar: 
![](resources/images/jniGraphics/gradleSync.JPG)


<br>


<a name="setupApp"></a>
## Setting up a native Android App:
Due to the nature of Android we cannot launch native app directly. Instead we must create a wrapper Java app that calls into our native code. This may seem undesirable at first, but it allows you to Initialize your app in Java and then call into lower level native code when needed and simplifies things such as app layout.  

<br>

By default android logging is a little tedious so to get started we'll create a easier to use interface that can be shared across multiple Java classes. The finished `App` interface should look like: 
```Java
public interface App {

	static void Log(String msg)   { Log.i(LogPrefixStr("MSG"), msg); }
	static void Warn(String msg)  { Log.w(LogPrefixStr("WARN"), msg); }
	static void Error(String msg) { Log.e(LogPrefixStr("ERROR"), msg); }

	static void Panic(String msg) {
		Error(msg);
		System.exit(1);
	}

	static String LogPrefixStr(String suffix) {
		StackTraceElement trace[] = Thread.currentThread().getStackTrace();

		// Note:    trace[0] is native thread,
		//          trace[1] is java thread,
		//          trace[2] is LogPrefixStr,
		//          trace[3] is log call
		//          trace[4] is log call caller <- what we want

		final int callerIndex = 4;
		if(trace.length < callerIndex) {
			return " => UnknownClass.UnknownMethod:UnknownLine - " + suffix;
		}

		StackTraceElement caller = trace[callerIndex];
		return " => "+caller.getClassName()+"."+caller.getMethodName()+":"+caller.getLineNumber()+" - "+suffix;
	}
}
```

<br>

We can then create a default App:
```Java
package com.eecs487.demo;

import android.app.Application;

public class JniApplication extends Application
							implements App {

	public void onCreate() {
		super.onCreate();
		App.Log("Created application");
	}
}
```

<Br>

And default Activity:
```Java
package com.eecs487.demo;

import android.app.Activity;

public class JniActivity extends Activity
                         implements App {

	public void onCreate(Bundle savedState) {
		super.onCreate(savedState);
		App.Log("Created Activity");
    }
}

```


<!-- In this section we will set up a Java app that calls into native code.  -->


```xml
    <application
        android:name="com.eecs487.jniDemo.JniApp"
        android:allowBackup="false"
        android:fullBackupContent="false"
        android:supportsRtl="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:theme="@style/AppTheme"
    >

        <!-- Note: android:configChanges prevents the app from restarting 
                    when the listed configurations change -->
        <activity android:name="com.eecs487.jniDemo.JniActivity"
                  android:label="@string/app_name"
                  android:configChanges="orientation|screenLayout|screenSize|keyboardHidden" 
        >

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

        </activity>

    </application>
```


