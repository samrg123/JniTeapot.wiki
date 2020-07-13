#	 OpenGL ES 2.0 Graphics Programming for Android - JAVA

<br>

**Table of contents:**
---
> 1. [Overview of OpenGL ES on Android](#overview)  
>
> 2. [Setting up an OpenGL ES App](#setupApp)  
>       2.1 [Setting up the Manifest files](#setupManifest)  
>       2.2 [Setting up an Activity](#setupActivity)  
>       2.3 [Setting up a GLSurfaceView](#setupGlSurfaceView)  
>       2.4 [Setting up a GLSurfaceView.Renderer](#setupGLRenderer)
>
> 3. [Drawing To The Screen](#drawingToTheScreen)  
>       3.1 [Setting up A Vertex Buffer](#createVertexBuffer)  
>       3.2 [Setting up A Vertex Shader](#vertexShader)  
>       3.3 [Setting up A Fragment Shader](#FragmentShader)  
>       3.4 [Creating an OpenGL Render Program](#renderProgram)  
>       3.5 [Drawing the Vertex Buffer](#drawingVertexBuffer)    

<br>

---

<br>

<a name="overview"></a>
## Overview of how OpenGL ES 2.0 works on Android:
Android uses the following three classes to wrap the openGL ES (gles) native backend into JAVA

<br>

#### Activity:
This the class any application inherits from. It isn't part of gles, but is still essential for creating a gles app. It's used to instantiate your app and handles event callbacks from the OS such as like touch events.

<br>

#### GLSurfaceView:
gles only specifies how to render graphics, it doesn't specify any information about how the underlying windowing service should display graphics on the screen or handle graphics context switching across threads. This is instead handled by a separate OS specific graphics API (WGL on windows, GLX on Linux, CGL on OSX). Similarly Android uses the EGL API to create gles contexts and draw them to the screen. `GLSurfaceView` acts as a wrapper for this class and like its name implies, extends the View class used to display windows on the screen.

<br>

#### GLSurfaceView.Renderer:
This is the class used to update and draw to the gles context. It's important to know that Android creates a separate thread for for the gles context and that the context can only be updated from within that thread. This is achieved by overriding three abstract methods in `GLSurfaceView.Render`: 
1. **`onSurfaceCreated`**: Called when `GLSurface` creates a new EGL surface for drawing the gles context
2. **`onSurfaceChanged`**: Called when `GLSurface` changes the size of an existing EGL surface. <br><small>**Note:** this is also called when the surface is created with its initial dimensions</small>
3. **`onDrawFrame`**: Called before the current frame is drawn to screen

> **WARNING:** If you try to update the gles context outside of these three threads your the updates will be ignored! 

<br>

---

<br>

<a name="setupApp"></a>
## Setting up and OpenGL ES 2.0 App:
Here we will explain how to setup a the framework for an gles app on Android. There are four sections describing how to this, one for stetting up the Android manifest file and one for each class talked about in the [Overview](#overview). Because each of these classes work hand and hand with each other each section must be implemented before writing gles render code. 

<br>

<a name="SetupManifest"></a>
#### 2.1 Setting up the Manifest:
Because our app uses gles 2.0 we want to make sure that the app will only be installed on devices that support it. We enforce this requirement by adding the following line to the `AndroidManifest.xml` file:  
```xml
<!-- Tell the system this app requires OpenGL ES 2.0. -->
<uses-feature android:glEsVersion="0x00020000" android:required="true" />
```
> **Note:** If you want to use any OpenGL texture compression methods make sure to also add a <supports-gl-texture>. See [Example](https://developer.android.com/guide/topics/manifest/supports-gl-texture-element)

<br>

While we're here we also want to make sure that android knows what our default activity is by adding the following inside the `application` tag:
```xml
<activity android:name=".MyActivity">
    <intent-filter>

        <!-- Make this the default activity for the app -->
        <action android:name="android.intent.action.MAIN" />

        <!-- Show the activity in the android launcher drawer -->
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

<br>

The Final `AndroidManifest.xml` file should look something like:
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.eecs487.myapplication">

    <!-- Tell the system this app requires OpenGL ES 2.0. -->
    <uses-feature android:glEsVersion="0x00020000" android:required="true" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme"
    >
        <activity android:name=".MyActivity">
            <intent-filter>

                <!-- Make this the default activity for the app -->
                <action android:name="android.intent.action.MAIN" />

                <!-- Show the activity in the android launcher drawer -->
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

<br>

<a name="setupActivity"></a>
#### 2.2 Setting up the Activity:
Below is a code snippet of how to prepare an Activity for gles:

```java
public class MyActivity extends Activity {

	private MyGLSurfaceView glView;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);

        // Instantiate an EGL Surface View
        glView = new MyGLSurfaceView(this);

        // display the surface
        setContentView(glView);
	}
}
```

> **Note:** The *`savedInstanceState`* variable holds past information we saved about our activity in `Activity::onSaveInstanceState`. This gets called right before our app is purged from memory (`Activity::onDestroy` is not guaranteed to be called). Because we don't save any information to the bundle, *`savedInstanceState`* is null and we can safely ignore it

<br>

<a name="setupGlSurfaceView"></a>
#### 2.3 Setting up a GLSurfaceView:

Below is a code snippet of how to prepare a `GLSurfaceView` for gles
:
```java
public class MyGLSurfaceView extends GLSurfaceView {

    private Context activity;
    private MyRenderer renderer;

    MyGLSurfaceView(Context activity_) {

        // prepare the GLSurfaceView by calling its 
        // constructor with a handle to our activity
        super(activity_);
        activity = activity_;

        // Tell the GLSurfaceView eglFactory to create a egl 
        // context that supports openGLES 2.0
        setEGLContextClientVersion(2);

        // Instantiate our renderer and tell GLSurface to use it
        renderer = new MyRenderer(this);
        setRenderer(renderer);
    }
}
```
> **Note:** As it stands each time our app is paused GLSurfaceView will destroy our egl render context and recreate one when the app resumes. This saves resources when our app is no longer running in the foreground, but can lead to performance issues if our app is frequently paused. To resolve this call `setPreserveEGLContextOnPause(true)`  to inform `GLSurface` not to destroy the egl context. 

> **Note:** By default `GLSurfaceView` will render an new frame at the phones refresh rate. You can change this behavior by calling: `setRenderMode(RENDERMODE_WHEN_DIRTY)` to only render a frame when a surface is created and when `requestRender()` is called. This can help improve battery life if you are only updating the screen intermittently.  

<br>

<a name="setupGLRenderer"></a>
#### 2.4 Setting up a OpenGL Renderer:

Below is a code snippet of how to prepare a `GLSurfaceView.Renderer` for gles: 

```java
public class MyRenderer implements GLSurfaceView.Renderer {

    private GLSurfaceView view;
    private int width, height;

    public MyRenderer(GLSurfaceView v) {

        // Cache an referece to the GLSurfaceView we're attached to.
        // This will allow us to query the height and with of the surface 
        // as soon as our surface is created, but before Android tells us 
        // its dimensions in `onSurfaceChanged` is called.
 		view = v;
    }

    @Override
    public void onSurfaceCreated(GL10 gl10, EGLConfig eglConfig) {

        // Cache the initial Surface width and height (We'll use this later)
        width = view.getWidth();
        height = view.getHeight();
        
        // Initialize gles context by setting the back buffer clear color to white
        // Note: Color is in 'RGBA'
        GLES20.glClearColor(1.f, 1.f, 1.f, 1.f);

		Log("Created Surface: [width: "+width+", height: "+height+"]");
    }

    @Override
    public void onSurfaceChanged(GL10 gl10, int newWidth, int newHeight) {
    	Log("Surface Changed [newWidht: "+newWidth+", newHeight: "+newHeight+"]");

        // Update the gles viewport to reflect the new surface width and height.
        // Note: The glViewport controls the area of the surface that GLES20
        //       draws to.
    	GLES20.glViewport(0, 0, newWidth, newHeight);

    	width = newWidth;
    	height = newHeight;
    }

    @Override
    public void onDrawFrame(GL10 gl10) {
        
        // Draw over the previous rendered back buffer with 'glClearColor'
        GLES20.glClear(GLES20.GL_COLOR_BUFFER_BIT);
    }

    private static void Log(String msg) { 
        Log.d("Lab0Renderer - MSG", msg); 
    }
}
```
> **Note:** For backwards compatibility Android passes *`eglConfig`* and an OpenGL ES 1.0 context to each overridden function via *`gl10`*. Because we are using OpenGL ES 2.0 we can safely ignore these variables and just use the static global `GLES20` class to render instead. 

<br>

---

<br>

<a name="drawingToTheScreen"></a>
## Drawing to the Screen With OpenGL ES 2.0:
Drawing to the screen requires three main components. An array of vertices to draw, a program that tells the GPU how to position those vertices on the screen (Vertex Shader), and a program that tells the GPU how to color each pixel it draws to on the screen (Fragment Shader).

> **Note:** The Fragment shader technically tell the GPU how to color each fragment, not pixel. If antialiasing is used each pixel may be made up of multiple pixel samples or *fragments*. These fragments are then averaged together to produce the color of the underlying pixel.

<br>

<a name="createVertexBuffer"></a>
#### 3.1 Setting up A Vertex Buffer:
Because gles is accelerated by the GPU any information needed to draw an object to the screen must exist in the GPU's memory. Gles achieves this by working with *buffers*. These buffers represent blocks of memory that exist on the GPU and are referenced via an int handle. It's important to note that this memory does not exist in RAM and cannot be referenced like a traditional array. Instead data has to be uploaded or download to and from the device in chunks.

<br>

To get started lets create an array member variable to store handles to the buffers  gles allocates for us:
 ```java
private enum BufferIndex { Triangle, NumBuffers};
private int glBufferHandles[] = new int[BufferIndex.NumBuffers.ordinal()];
 ``` 
> **Note:** `ordinal()` returns the index of the of the enum member, so `NumBuffers.ordinal()` returns `1`. 

<br>

Next, we add the following line of code to `MyRenderer::onSurfaceCreated` to have gles allocate a buffer for us:
```java 
GLES20.glGenBuffers(glBufferHandles.length, // Number of buffers to create 
                    glBufferHandles,        // location to store buffer handles 
                    0   // start offset into glBufferHandles to place buffer handles
                    );
```

<br>

We create some Error Checking functions: 
```java 
private static  void Error(String msg) { 
    Log.e("Lab0Renderer - ERROR", msg); 
}

private static void Panic(String msg) {
    Error(msg);
    System.exit(1);
}
```

<br>

And make sure `glGenBuffers` succeeded by adding the following after we call it:
```java
AssertNoGLError();
```

<br>

Next, we create some vertices for a triangle. Because OpenGL has a native backend we must allocate this array in native memory instead of the Java address space. We can do this with the following Method:
```java
private static FloatBuffer AllocateFloatBuffer(float[] initVals) {

    // create native buffer that is contiguous in native memory 
    // (Java arrays can be out of order)
    // Note: 4 bytes per float
    FloatBuffer buffer = ByteBuffer.allocateDirect(initVals.length * 4).order(ByteOrder.nativeOrder()).asFloatBuffer();

    buffer.put(initVals); // fill buffer with initVals
    buffer.rewind(); // set buffer pointer to start of buffer

    return buffer;
}
```

<br>

And calling it in `MyRenderer::onSurfaceCreated` with:
```java 
FloatBuffer triangleVerts = AllocateFloatBuffer(new float[] {
    .25f, .25f, // Vertex 1 (x,y)
    .75f, .25f, // Vertex 2 (x,y)
    .50f, .75f  // Vertex 3 (x,y)
});
```

<br>

Finaly, we can upload *`triangleVerts`* to the GPU with: 
```java
// attach the triangle buffer we created to our GLES20 context
GLES20.glBindBuffer(GLES20.GL_ARRAY_BUFFER, // Type of buffer
                    glBufferHandles[BufferIndex.Triangle.ordinal()]);

// upload triangle vertices to the GPU buffer
GLES20.glBufferData(GLES20.GL_ARRAY_BUFFER,     // Type of buffer
                    4*triangleVerts.capacity(), // size of buffer
                    triangleVerts,              // initialization data
                    GLES20.GL_STATIC_DRAW       // buffer optimization hint (read only)
                    );
```
> **Note:** The 'buffer optimization hint' is only a hint, `GL_STATIC_DRAW` doesn't prevent you from writing to the buffer, but doing so will incur a significant performance hit as the GPU memory will have to be remapped to RAM    

<br>

The final `MyRenderer::onSurfaceCreated` should look like:
```java
@Override
public void onSurfaceCreated(GL10 gl10, EGLConfig eglConfig) {

    // Cache the initial Surface width and height (We'll use this later)
    width = view.getWidth();
    height = view.getHeight();

    // Tell gles to allocate some buffers for us
    GLES20.glGenBuffers(glBufferHandles.length, //Number of buffers to create
                        glBufferHandles,        // location to store buffer handles
                        0 // start offset into glBufferIndexes to place buffer handles
                        );
    AssertNoGLError();

    // create a native array of vertices for our triangle
    FloatBuffer triangleVerts = AllocateFloatBuffer(new float[] {
        .25f, .25f, // Vertex 1 (x,y)
        .75f, .25f, // Vertex 2 (x,y)
        .50f, .75f  // Vertex 3 (x,y)
    });

    // attach the triangle buffer we created to our GLES20 context
    GLES20.glBindBuffer(GLES20.GL_ARRAY_BUFFER, // Type of buffer
                        glBufferHandles[BufferIndex.Triangle.ordinal()]);

    // upload triangle vertices to the GPU buffer
    GLES20.glBufferData(GLES20.GL_ARRAY_BUFFER,     // Type of buffer
                        4*triangleVerts.capacity(), // size of buffer
                        triangleVerts,              // initialization data
                        GLES20.GL_STATIC_DRAW       // buffer optimization hint (read only)
                        );

    // Initialize gles context by setting the back buffer clear color to white
    GLES20.glClearColor(1.f, 1.f, 1.f, 1.f);

    Log("Created Surface: [width: "+width+", height: "+height+"]");
}
```

<br>

---

<br>

<a name="vertexShader"></a>
#### 3.2 Setting up A Vertex Shader:
In favor of efficiency, flexibility, and ease of hardware implementation gles 2.0 abandons the idea of a fixed function render pipeline. Instead gles requires the user to program shaders which get executed on the GPU and control how information gets rendered to the screen. Shaders are written in the 'OpenGL Shading Language' (GLSL) which gets compiled at runtime and uploaded to GPU. Because of this shaders are written as source code strings.  

<br>

We add the following vertex shader member to `MyRenderer`: 
```java
private final String vertexShaderSource =   "attribute vec4 v4Position;"    +
                                            "void main() {"                 +
                                            "   gl_Position = v4Position;"  +
                                            "}";
```

> **Note:** TODO: attribute!!!!

> **Note:** TODO: gl_Position!!!!

> **Note:** TODO: SIMD!!!!

>       3.3 [Setting up A Fragment Shader](#FragmentShader)  
>       3.4 [Creating an OpenGL Render Program](#renderProgram)  
>       3.5 [Drawing the Vertex Buffer](#drawingVertexBuffer)  