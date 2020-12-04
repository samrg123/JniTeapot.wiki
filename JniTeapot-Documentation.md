#    JniTeapot

<br>

**Table of contents:**
---
> 1. [JniTeapot Summary](#summary)
>
> 2. [JniTeapot High Level Overview](#overview)
>   
> 3. [Programming Reference](#reference)  
>       3.1 [ArWrapper](#ref_arWrapper)  
>       3.2 [GlObject](#ref_glObject)  
>       3.3 [GlSkybox](#ref_glSkybox)  
>
> 4. [Useful Resources](#resources)  
>       4.1 [Math](#res_math)      
>       4.2 [Graphics](#res_graphics)      
>       4.3 [OpenGl](#res_opengl)      
>       4.4 [Hardware](#res_hardware)      
>       4.5 [Android](#res_android)   
> 4. [Future Goals](#future)   

<br>

---

<a name="summary"></a>
## JniTeapot Summary:
![screenshot](resources/jniGraphics/images/Screenshot_1.png)

The purpose of our project was for the team to learn new skills regarding ARCore, OpenGL, and graphics programming. We wanted to try to recreate near cutting edge technology in mobile AR graphics, which was creating real time reflections for virtual objects. Our idea was to write to a cubemap in real time, based off the camera. As the user "scans" their room with our app, a cubemap is built up. With that cubemap, we are able to render a reflective sphere. This makes the reflective sphere look more realistic, since it is actually reflecting the contents of the users room! With this technology, we can further blur the line between the virtual and actual reality. 


<br>

---

<br>

<a name="overview"></a>
## Section 2: JniTeapot High Level Overview:

The goal of this project is to implement our approach to real-time reflections for augmented reality. This project uses ARCore for tracking and pose estimation of the mobile device, and uses OpenGL to render a reflective object. 

We use [cubemaps](https://en.wikipedia.org/wiki/Cube_mapping) for representing reflections for virtual objects since computing the reflection at render time is highly optimized on modern GPUs. This breaks up our project into three parts:

### Setting up ARCore

ARCore is Android's augmented reality framework that includes functionality such as pulling camera textures, tracking device pose, and even machine learning models to estimate depth of a scene from movement and context. This project was written in C++ using the Android NDK, so we used the ARCore NDK bindings that can be found [here]((https://developers.google.com/ar/reference/c)).

The main entry point to ARCore is the `ArSession`. However, since ARCore (included in Google Play Services for AR) isn't always installed, it's important to first check if it is installed and if not, request an install. The following is a simple example of initializing an `ArSession` based on our code from `ARWrapper.h` which implements all ARCore-related functionality in this project. 

```c++
ArSession* arSession;

ArAvailability arCoreAvailability;
ArCoreApk_checkAvailability(jniEnv, jActivity, &arCoreAvailability);
    
if(arCoreAvailability != AR_AVAILABILITY_SUPPORTED_INSTALLED) {
    ArInstallStatus installStatus;
    ArCoreApk_requestInstall(jniEnv, jActivity, 1, &installStatus);
    // If ArCore was installed from open play store prompt update the install status
    if(installStatus == AR_INSTALL_STATUS_INSTALL_REQUESTED) {
        ArCoreApk_requestInstall(jniEnv, jActivity, 0, &installStatus);
    }       
}
    
ArConfig* arConfig;
ArConfig_create(arSession, &arConfig);
// Note: InstantPlacement and AugmentedImages have significant CPU overhead so we disable them
ArConfig_setInstantPlacementMode(arSession, arConfig, AR_INSTANT_PLACEMENT_MODE_DISABLED);
ArConfig_setAugmentedImageDatabase(arSession, arConfig, nullptr);
ArSession_configure(arSession, arConfig);
ArConfig_destroy(arConfig);
```
Now that we have an initialized `ArSession`, we can call `ArSession_resume(arSession)` to tell ARCore that we are ready to start tracking. We can now start using it to query information about the camera pose. This involves creating an `ArFrame`, `ArCamera`, and `ArPose`. Example code based on our code from `ARWrapper.h` to get the camera pose is below:

```c++
ArFrame* arFrame;
ArPose* cameraPose;
ArCamera* arCamera;

ArFrame_create(arSession, &arFrame);
ArPose_create(arSession, nullptr, &cameraPose);
ArFrame_acquireCamera(arSession, arFrame, &arCamera);

ArSession_update(arSession, arFrame);
ArCamera_getDisplayOrientedPose(arSession, arCamera, cameraPose);
ArPose_getPoseRaw(arSession, cameraPose, rawPose.vals); // rawPose.vals now stores 7 values (4 quaternion, 3 xyz)
```

The other important information we need from ARCore is the *projection matrix*, which depends on physical properties of the phone's camera lens such as its field of view. We will discuss how this is used in the next section. This can be accessed using `            ArCamera_getProjectionMatrix(arSession, arCamera, nearPlane, farPlane, projMatrix.values);`.


To access the camera's image as an OpenGL texture, after creating an OpenGL EGL texture, one can call `ArSession_setCameraTextureName(arSession, eglTextureId)` to tell ARCore to put the camera image in the texture with the given ID. 


### Rendering a reflective sphere

The first step in rendering any 3D object is having a good representation of that object, which primarily includes the object's mesh. Our project supports loading [OBJ](https://en.wikipedia.org/wiki/Wavefront_.obj_file) files, which are essentially a list of vertices, faces, and optionally normals. If normals are not present in the file, we compute them ourselves by taking the cross product of the vectors between the 3 points on a face. Once we have our vertices, faces, and normals loaded in, we copy them to the GPU. Since the mesh doesn't change after load-time (in our use case), we only need to do this once. To do this, we use `glBindBuffer` to create a [VBO](https://en.wikipedia.org/wiki/Vertex_buffer_object). At this point, it is also common to load a texture for the object; however, since we focused on reflection for smooth metallic objects for this project, we neglected to perform this step. 

Once our object is fully loaded in, we can start drawing it. To draw an object, we will use a vertex shader and a fragment shader. The vertex shader can be thought of as being run once for each vertex in our object. When rendering a 3D object, it is usually responsible for transforming the object's vertex, which lives in *object space*, to *view space* and/or *clip space*. The transformation from *object space* to *world space* is done using the *model matrix*. The transformation from *world space* to *view space* is done using the *view matrix*. The transformation from *view space* to *clip space* is done using the *projection matrix* (also called *perspective matrix* when perspective projection is used). For more information on these terms, check out [this explanation](https://www.scratchapixel.com/lessons/3d-basic-rendering/perspective-and-orthographic-projection-matrix). Essentially, this process outputs 2D vertices that represent the original vertices' corresponding positions on the screen. In addition to transforming vertices, we also transform normals, light directions and more in the vertex shader. All of this information is passed into the fragment shader, which is the next step in the standard render pipeline and can be thought of as outputting a color for each pixel in the output image. Note how the fragment shader runs per **pixel**, while the vertex shader runs per **vertex**. The output attributes from the vertex shader must be interpolated between pixels so we can get varying values per pixel. This is usually done automatically by OpenGL when declaring an `out` from the vertex shader. Our fragment shader implements the [Phong lighting model](https://en.wikipedia.org/wiki/Phong_reflection_model) with modifications for cubemapped reflections. Given a cubemap, we can compute the reflect the vector from the camera to the object across the object's normal at that position, and use a cubemap sampler to look up the correct texel. 

A more in-depth overview of this can be found in [our implementation of GlObject](#ref_glObject).

### Generating a cubemap

Our real time reflection cubemap is generated using information from the camera. 

Each time we get a new image from the camera, we attempt to write part of this camera background to all 6 faces. This gets done vertex and fragment shaders in GLSkybox. 

The vertex shader calculates which position of the camera image each face should write to. This gets a bit tricky, since a cubemap is 3d, while each face of the cubemap and the camera image is 2d. Thus, we have to convert each position in each face of the cubemap into a "fakeWorldPos". This fakeWorldPos is the position of each cubemap vertex in 3d space. This translation is different for each face. We used the following graphic to convert these positions to 3 positions, sourced here: https://www.khronos.org/opengl/wiki/Cubemap_Texture

From there, we have our coordinates in 3d space. We then multiply this by the view matrix. 

This translates the world coordinates to camera coordinates. We use this to write the camera texture to our cubemap face textures in our fragment shader. To do this, we first have to check to make sure our viewPos is within the camera bounds. This is to ensure we are only overwritting textures that the camera actually sees. Then, if it is in bounds, we just set the fragColor to the color we see in the camera texture. 

This happens for each face in the cubemap. Our bounds checking ensures that the cubemap faces are only getting written to when the camera can "see" them. 

For a more in depth look of our code and shaders, see [Mapping the cubemap for realtime reflections](<https://github.com/UM-EECS-441/graphics/wiki/Mapping-the-cubemap-for-realtime-reflections>) and [GlSkybox](ref_glSkybox).


<br>

---

<br>


<a name="reference"></a>
## Section 3: JniTeapot Code Reference:

Our project is made up of GlObjects, which are rendered in AR by the ARWrapper class. 

<a name="ref_arWrapper"></a>
### ARWrapper:
This is a wrapper class for ARcore

```c++
bool IsDepthSupported()
```
Returns if depth perception is supported on the current device. See https://developers.google.com/ar/discover/supported-devices for a list of devices that support depth.

```c++
void ConfigureSession() 
```
Initializes and configures the ArSession. There should only be one ArSession running at a time.

```c++
inline Mat4<float> ProjectionMatrix(float nearPlane, float farPlane) const {
```
Takes in the the distance to the near Z-clipping plane and the distance to the far Z-clipping plane. Returns a 4x4 matrix representing the Projection Matrix. 
- [What is a Projection Matrix?](<https://www.scratchapixel.com/lessons/3d-basic-rendering/perspective-and-orthographic-projection-matrix/projection-matrix-introduction>) 
- [How does the math work?](<http://ogldev.atspace.co.uk/www/tutorial12/tutorial12.html>)

```c++
inline void SetEglCameraTexture(GLuint eglTexture)
```
This tells the program what texture to write the camera to. EglTexture comes from ARcore. 

```c++
void UpdateScreenSize(int width_, int height_, int rotation = 1)
```
Takes in a width, height, and rotation, and updates the render screen size to that width and height with that rotation. 0 being an upright position, and 1 being rotated 90 degrees. 

```c++
void InitializeARWrapper(void* jniEnv, jobject jActivity) {
```
Initializes the ARWrapper class, including the arFrame, cameraPose, and arCamera. 

```c++
inline GlTransform UpdateFrame()
```
Updates camera position each frame. RawPose gets the position and rotation of the phone camera. 


<a name="ref_glSkybox"></a>
### GlSkybox:
This is the class containing the functionality for our cubemap for real time reflections. 

```c++
inline void UpdateMipMaps()
```
Updates the [mipmaps](<https://en.wikipedia.org/wiki/Mipmap>) of our cubemap textures to avoid anti-aliasing. 

```c++
inline void UpdateUniformBlock() {
```
Updates uniform block information for the gpu. 

```c++
GlSkybox(const SkyboxParams &params): GlRenderable(params.camera), generateMipmaps(params.generateMipmaps) {
```
Initialized our skybox cubemap.

```c++
void UpdateTexture(const GlContext* context) {
```
Draws the camera texture to our cubemap depending on the rotation of the camera. For more information on the process, see https://github.com/UM-EECS-441/graphics/wiki/Mapping-the-cubemap-for-realtime-reflections

```c++
void Draw() {
```

Draws the cubemap as a background of our AR program. 
<br>

---

<br>


<a name="resources"></a>
## Section 4: Useful Resource:
Below is listed a collection of resources we found useful during the development of the project.

<a name="res_math"></a>
#### 4.1 Math
This is a collection of math resources that used to create the  Quaternion library:

1. [A Fast Compact Approximation of the Exponential Function](<https:Documents/A Fast Compact Approximation of the Exponential Function.pdf>) - A paper showcasing a technique for approximating *ln* and how to minimize its error. Used in `mathUtil.h` for `FastPow10`
2. [Quaternion](<https:Documents/Quaternion.pdf>) - A paper explaining the mathematical properties of Quaternions
3. [Quaternion Interpolation](<https:Documents/Quaternion Interpolation.pdf>) - A paper explaining the pros and cons of different interpolation methods.
4. [Rotating Objects Using Quaternions](<https:Documents/Rotating Objects Using Quaternions.pdf>) - A blog showing how to implement useful Quaternion methods in C.

5. [Bithacks](https://graphics.stanford.edu/~seander/bithacks.html) - A website chalked full of fast algorithms for graphics programing. Used while programing `mathUtil.h`

6. [The Bit Twiddler](https://bits.stephan-brumme.com/) - A website that goes more into depth about how some of the `Bithacks` algorithms work and benchmarks them against other algorithms. 

<a name="res_graphics"></a>
#### 4.2 Graphics
This is a collection of graphics resources that used to gain an understanding of shading and lighting resources:

1. [Reflection Models](<https:/Documents/Reflection Models.pdf>) - A presentation outlining how several different reflection models work and should visual examples of them.

2. [Triangle Strips](<https:/Documents/Triangle Strips.pdf>) - A paper talking about how triangle strips work and showing an efficient algorithm for making a cube using 14 vertices.

3. [Phong Reflection Model Wiki](https://en.wikipedia.org/wiki/Phong_reflection_model) - The wiki page for how the Phong shading and reflection model works. Used to program Phong reflections in `GlObject.h`

<a name="res_opengl"></a>
#### 4.3 OpenGl
This is a collection of OpenGl resources used to write OpenGl code:

1. [EGL 1.5 Specification](<https:Documents/EGL 1.5 Specification.pdf>) - Full Specification for EGL 1.5. Used in `GlContext.h`

2. [GLES 3.1 Full Specification](<https:Documents/GLES 3.1 Full Specification.pdf>) - Full Specification for GLES 3.1

3. [GLES Shading Language Specification](<https:Documents/GLES Shading Language Specification.pdf>) - Full Specification for the GLES Shading language 1.0. Used to help write shaders throughout the project.

4. [GLSL ES Specification 3.20](<https:Documents/GLSL ES Specification 3.20.pdf>) - Full Specification for the GLES Shading language 3.2. Used to help write shaders throughout the project. <br> **Warning:** This project uses GLES 3.1 because GLES 3.2 is not currently supported by the Android emulator. Because of this GLES 3.2 specific features listed in the specification such as geometry shaders are not supported by the project.

<a name="res_hardware"></a>
#### 4.4 Hardware
This is a collection of resources used to get a loose understanding of how mobile CPU and GPU architecture work and differ from PCs:

1. [Adreno Developer Guide](<https:Documents/Adreno Developer Guide.pdf>) - A guide full of developer tip for the Adreno Mobile GPUs.

2. [Armv8-A Instruction Set Architecture](<https:Documents/Armv8-A Instruction Set Architecture.pdf>) - A reference to the Mobile Arm 8 instruction set.

3. [CUDA-ptx_isa_1.4](<https:Documents/CUDA-ptx_isa_1.4.pdf>) - A reference to the CUDA PTX instruction set for NVIDIA GPUs. Used to compare desktop GPUs to Mobile GPUs.

4. [GT200 instruction Benchmark](<https:Documents/GT200 instruction Benchmark.pdf>) - A paper benchmarking PTX instructions for the GT200 GPU. Used to see a relative comparison of instruction throughput on GPUs. Specifically used to compare trig instructions to square root instructions. 

<a name="res_android"></a>
#### 4.5 Android
This is a collection of Android resources used to figure out how the Android and ARCore API works:

1. [Android Source Code Repo](https://cs.android.com/android) - The Android open source repo. Useful for searching and reading the Android source code when the documentation is unclear.

2. [Android NDK Reference](https://developer.android.com/ndk/reference) - The Android Native Development Kit reference. Used to find documentation on Native Android programming.

3. [ArCore NDK Reference](https://developers.google.com/ar/reference/c) - The Android NDK ArCore Reference. Used to understand how to interface with ArCore. 


<br>

---
<a name="resources"></a>
## Section 5: Future Goals:
Within one semester, we were able to implement a base project that made real time AR reflections. We have many ideas one how to make our ideas better, and more realistic. 

1. **Utilizing the depth buffer** - In our code, we already have a function that determines if a device is able to support depth scanning. If it is, we want to use that depth information to be able to build better and more accurate cubemaps. We would use the ARcore's [Depth API](<https://developers.google.com/ar/develop/java/depth/overview>). We could then translate this depth information from the camera to be used in each objects' cubemap. This makes it so the reflection is more accurate, since it utilizes depth information. Real life objects closer to the reflective AR sphere should appear larger, despite how far the object was from the camera when scanned. 

2. **Reflection of other virtual objects** - Currently, when there are two objects in the scene, they both have the same cubemap, and don't reflect each other. By adding depth, we can have it so objects at different points would have different looking cubemaps. However, the cubemaps will still not contain the reflection of the other object. To make our scene more realistic, virtual objects should be reflected like real ones. We can probably achieve this by calculating virtual cubemaps with only our virtual objects, and overlaying the virtual cubemap with our existing cubemap. 

3. **Box projected cubemap** - One way to have a more accurate cubemap is with a [box projected cubemap](<https://seblagarde.wordpress.com/2012/09/29/image-based-lighting-approaches-and-parallax-corrected-cubemap/>). This is a roomscale cubemap that does not assume each face is infinitly far away. This seems optimal for our application of more indoor settings. We can roughly assume that what the camera is seeing is the walls of a room, so it should be reflected a "wall" distance away. The problem may be finding the correct dimensions for this boxed cubemap. If we can get a roomscale cubemap, perhaps we only need one cubemap per object, and just translate the object's reflection based off it's position in the room. 

<br>