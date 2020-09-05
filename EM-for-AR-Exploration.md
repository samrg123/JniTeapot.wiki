1. Can we use Vulkan instead of OpenGL?
   - It doesn't look like Vulkan is supported by ARCore (https://github.com/google-ar/arcore-android-sdk/issues/258).
2. Can we use Kotlin instead of Java?
   - Yes, Kotlin seems to be a drop-in replacement for Java and we should be able to use it for everything on the JVM side of things. We will most likely use C++ with the NDK for the native graphics backend.
3. How much is already done on EM for AR in ARCore (and ARKit+Reality Engine and Unity’s AR Foundation)? How well done?
   - Unity has an [implementation](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@2.1/manual/environment-probe-manager.html) of reflections in AR using an "environment probe"
4. Read up on some research papers to find out the state of the art.
   - https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.649.2638&rep=rep1&type=pdf
       - This paper (from 2004) discusses techniques to create a cube map for reflections for AR. It predates mobile AR but still has good information.
   - https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=6402546
       - Good discussion of various rendering techniques applied to a mixed scene of both virtual and real objects
5. Limitations of latest mobile GPUs?


Ideas (from someone without much formal graphics experience):
- A cubemap seems to be the best type of environment map to use for various reasons. However, creating this cube map from 2D camera data could pose a challenge. Would it make sense to maintain a point cloud of pixels with depth (from ARCore Depth API) and directly sample that when computing reflections? Or will this incur a large performance cost?