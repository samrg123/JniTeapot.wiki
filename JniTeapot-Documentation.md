#    JniTeapot

<br>

**Table of contents:**
---
> 1. [JniTeapot Summary](#summary)
>
> 2. [JniTeapot High Level Overview](#overview)
>   
> 3. [Programming Reference](#reference)  
>       3.1 [GlText](#ref_glText)  
>       3.2 [GlCamera](#ref_glCamera)  
>       3.3 [GlSkymap](#ref_glSkymap)  
>       3.4 [ArWrapper](#ref_arWrapper)  
>       3.5 [GlObject](#ref_glObject)
>
> 4. [Useful Resources](#resources)  
>       4.1 [Math](#res_math)      
>       4.2 [Graphics](#res_graphics)      
>       4.3 [OpenGl](#res_opengl)      
>       4.4 [Hardware](#res_hardware)      
>       4.5 [Android](#res_android)      

<br>

---

<a name="summary"></a>
## JniTeapot Summary:
XXXXXX


<br>

---

<br>

<a name="overview"></a>
## Section 2: JniTeapot High Level Overview:

The goal of this project is to implement our approach to real-time reflections for augmented reality. This project uses ARCore for tracking and pose estimation of the mobile device, and uses OpenGL to render a reflective object. 

We use [cubemaps](https://en.wikipedia.org/wiki/Cube_mapping) for representing reflections for virtual objects since computing the reflection at render time is highly optimized on modern GPUs. This breaks up our project into three parts:

#### Setting up ARCore

#### Rendering a reflective sphere

The first step in rendering any 3D object is having a good representation of that object, which primarily includes the object's mesh. Our project supports loading [OBJ](https://en.wikipedia.org/wiki/Wavefront_.obj_file) files, which are essentially a list of vertices, faces, and optionally normals. If normals are not present in the file, we compute them ourselves by taking the cross product of the vectors between the 3 points on a face. Once we have our vertices, faces, and normals loaded in, we copy them to the GPU. Since the mesh doesn't change after load-time (in our use case), we only need to do this once. To do this, we use `glBindBuffer` to create a [VBO](https://en.wikipedia.org/wiki/Vertex_buffer_object). At this point, it is also common to load a texture for the object; however, since we focused on reflection for smooth metallic objects for this project, we neglected to perform this step. 

Once our object is fully loaded in, we can start drawing it. To draw an object, we will use a vertex shader and a fragment shader. The vertex shader can be thought of as being run once for each vertex in our object. When rendering a 3D object, it is usually responsible for transforming the object's vertex, which lives in *object space*, to *view space* and/or *clip space*. The transformation from *object space* to *world space* is done using the *model matrix*. The transformation from *world space* to *view space* is done using the *view matrix*. The transformation from *view space* to *clip space* is done using the *projection matrix* (also called *perspective matrix* when perspective projection is used). For more information on these terms, check out [this explanation](https://www.scratchapixel.com/lessons/3d-basic-rendering/perspective-and-orthographic-projection-matrix). Essentially, this process outputs 2D vertices that represent the original vertices' corresponding positions on the screen. In addition to transforming vertices, we also transform normals, light directions and more in the vertex shader. All of this information is passed into the fragment shader, which is the next step in the standard render pipeline and can be thought of as outputting a color for each pixel in the output image. Note how the fragment shader runs per **pixel**, while the vertex shader runs per **vertex**. The output attributes from the vertex shader must be interpolated between pixels so we can get varying values per pixel. This is usually done automatically by OpenGL when declaring an `out` from the vertex shader. Our fragment shader implements the [Phong lighting model](https://en.wikipedia.org/wiki/Phong_reflection_model) with modifications for cubemapped reflections.

Given a cubemap, it is fairly trivial to add reflectivity to the standard Phong lighting model. 

 More specific explanation can be found in [our implementation of GlObject](#ref_glObject).

#### Generating a cubemap


<br>

---

<br>


<a name="reference"></a>
## Section 3: JniTeapot Code Reference:

Our project is made up of GlObjects, which are rendered in AR by the ARWrapper class. 

<a name="ref_arWrapper"></a>
## ARWrapper:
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


<a name="ref_glSkymap"></a>
## GlSkybox:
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

<br>