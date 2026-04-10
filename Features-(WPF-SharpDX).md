WPF SharpDX/UWP versions are implemented based on DirectX 11. It uses similar concept from WPF native 3D rendering, with fully XAML compatible Scene Graphs and custom forward renderer. 

Core version is the back bone implementation of the SharpDX versions. User needs to provide custom render loop and mouse keyboard events.

### Meshes and Renderings
* Mesh, Point, Line, Basic Particle, Billboards, Volume
* Instancing, Bone Skinning, Mesh Cross Section, Screen Quad
* Environment Map, Shadow Map, Dynamic Sphere Reflection
* Manual adjust rendering order.
* Screen Clone

### Materials
* BlinnPhong (Default)
* Physics Based Rendering
* Normal and Normal Vector
* Diffuse
* Position
* Vertex Color
* ColorStripe Sampling
* Volume

### Post Effects
* Bloom
* FXAA
* Mesh Outline
* Mesh XRay

![Material](https://github.com/helix-toolkit/helix-toolkit.github.io/blob/master/assets/HelixToolkit/SharpDX/MaterialDemo.PNG)
![ModelLoader](https://github.com/helix-toolkit/helix-toolkit.github.io/blob/master/assets/HelixToolkit/SharpDX/PBRHelmet.PNG)
![PostEffects](https://github.com/helix-toolkit/helix-toolkit.github.io/blob/master/assets/HelixToolkit/SharpDX/PostEffects.PNG)
![BoneSkinning](https://github.com/helix-toolkit/helix-toolkit.github.io/blob/master/assets/HelixToolkit/SharpDX/SkeletonAnimation.PNG)
![VolumeRendering](https://github.com/helix-toolkit/helix-toolkit.github.io/blob/master/assets/HelixToolkit/SharpDX/VolumeRendering.png)