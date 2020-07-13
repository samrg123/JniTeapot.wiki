#	 OpenGL ES 2.0 Graphics Programming for Android - JAVA



**Table of contents:**
---
> 1. [Overview of OpenGL ES on Android](#overview)
> 2. [Setting up an OpenGL ES App](#setupApp)  
>       2.1. [Setting up an Activity](#setupActivity)  
>       2.2. [Setting up a GLSurfaceView](#setupGlSurfaceView)  
>       2.3. [Setting up a GLSurfaceView.Renderer](#setupGLRenderer)
---

<a name="overview"></a>
## Overview of how OpenGL ES 2.0 works on Android:
Android uses the following three classes to wrap the openGL ES (gles) native backend into JAVA

#### Activity:
> This the class any application inherits from. It isn't part of gles, but is still essential for creating a gles app. It's used to instantiate your app and handles event callbacks from the OS such as like touch events.

#### GLSurfaceView:
> gles only specifies how to render graphics, it doesn't specify any information about how the underlying windowing service should display graphics on the screen or handle graphics context switching across threads. This is instead handled by a separate OS specific graphics API (WGL on windows, GLX on Linux, CGL on OSX). Similarly Android uses the EGL API to create gles contexts and draw them to the screen. `GLSurfaceView` acts as a wrapper for this class and like its name implies, extends the View class used to display windows on the screen.

#### GLSurfaceView.Renderer:
> This is the class used to update and draw to the gles context. It's important to know that Android creates a separate thread for for the gles context and that the context can only be updated from within that thread. This is achived by overriding three abstract methods in `GLSurfaceView.Render`: 
> 1. **onSurfaceCreated**: Called when `GLSurface` creates a new EGL surface for drawing the gles context
> 2. **onSurfaceChanged**: Called when `GLSurface` changes the size of an existing EGL surface. <br><small>**Note:** this is also called when the surface is created with its initial dimensions</small>
> 3. **onDrawFrame**: Called before the current frame is drawn to screen
>
> **WARNING:** If you try to update the gles context outside of these three threads your the updates will be ignored! 

---

<a name="setupApp"></a>
## Setting up and OpenGL ES 2.0 App:
Here we will explain how to setup a the framework for an gles app on Android. There are three sections describing how to this, one for each class talked about in the [Overview](#overview). Because each of these classes work hand and hand with each other each section must be implemented before writing gles render code. 

<a name="setupActivity"></a>
#### 1. Setting up the Activity:
> Below is a code snippet of how to prepare an Activity for gles. We start out instantiating an instance of our GLSurfaceView and then telling our activity to draw it to the screen.
> 
> **Note:** The ***`savedInstanceState`*** variable holds past information we saved about our activity in **Activity::onSaveInstanceState**. This gets called right before our app is purged from memory (onDestroy is not guaranteed to be called). Because we don't save any information to the bundle, ***`savedInstanceState`*** is null and we can safely ignore it.

```java
public class MyActivity extends Activity {

	private MyGlSurfaceView glView;

	@Override
	protected void onCreate(Bundle savedInstanceState) {

        //Instantiate an EGL Surface View
        glView = new MyGlSurfaceView(this);

        // display the surface
        setContentView(glView);
	}
}
```

<a name="setupGlSurfaceView"></a>
#### 1. Setting up a GLSurfaceView:

> Below is a code snippet of how to prepare a `GLSurfaceView` for gles. First we prepare the `GLSurfaceView` by calling its constructor with a handle to our activity. Next we tell  `GLSurfaceView` to create an Open GL ES 2.0 compatible EGL context via `setEGLContextClientVersion`. Finally we instantiate and attach our renderer to the surface via `setRenderer`.
> **Note:** As it stands each time our app is paused GLSurfaceView will destroy our egl render context and recreate one when the app resumes. This saves resources when our app is no longer running in the foreground, but can lead to performance issues if our app is frequently paused. To resolve this call **setPreserveEGLContextOnPause(true)**  to inform `GLSurface` not to destroy the egl context. 

```java
public class MyGlSurfaceView extends GLSurfaceView {

    private Context activity;
    private MyRenderer renderer;

    MyGlSurfaceView(Context activity_) {
        super(activity_);
        activity = activity_;

        // tell GLSurfaceView eglFactory to create a egl context that supports openGLES 2.0
        setEGLContextClientVersion(2);

        // instantiate our renderer and tell GLSurface to use it
        renderer = new MyRenderer(this);
        setRenderer(renderer);
    }
}
```

<a name="setupGLRenderer"></a>
#### 1. Setting up a OpenGL Renderer:

> Below is a code snippet of how to prepare a `GLSurfaceView.Renderer` for gles. First when our constructor is called we cache an referece to the GLSurfaceView we're attached to. This will allow us to query the height and with of the surface as soon as our surface is created, but before Android tells us its dimensions in `onSurfaceChanged` is called. Next, we initialize our gles context by setting the back buffer clear color to white in `onSurfaceCreated`. We use this color to draw over the previous rendered back buffer in `onDrawFrame`. Finally, We each time the dimensions of our GlSurface change, we update the gles viewport to reflect the changes in `onSurfaceChanged`. This controls the area of the surface that gles draws to.
> **Note:** For backwards compatiblity Android passes an OpenGL ES 1.0 context to each overridden function via ***`gl10`***. Because we are using OpenGL ES 2.0 we can safely ignore this variable and use the static global **`GLES20`** class to render instead. 

```java
public class MyRenderer implements GLSurfaceView.Renderer {

    private GLSurfaceView view;
    private int width, height;

    public Lab0Renderer(GLSurfaceView v) {
 		view = v;
    }

    @Override
    public void onSurfaceCreated(GL10 gl10, EGLConfig eglConfig) {

        width = view.getWidth();
        height = view.getHeight();
        
        // Tell opengl to clear backbuffer to white
        GLES20.glClearColor(1.f, 1.f, 1.f, 1.f);

		Log("Created Surface: [width: "+width+", height: "+height+"]");
    }

    @Override
    public void onSurfaceChanged(GL10 gl10, int newWidth, int newHeight) {
    	Log("Surface Changed [newWidht: "+newWidht+", newHeight: "+newHeight+"]");

    	GLES20.glViewport(0, 0, newWidth, newHeight);

    	width = newWidth;
    	height = newHeight;
    }

    @Override
    public void onDrawFrame(GL10 gl10) {
        
        // Clear the backbuffer
        GLES20.glClear(GLES20.GL_COLOR_BUFFER_BIT);
    }

    private static void Log(String msg) { Log.d("Lab0Renderer - MSG", msg); }
}
```
---


