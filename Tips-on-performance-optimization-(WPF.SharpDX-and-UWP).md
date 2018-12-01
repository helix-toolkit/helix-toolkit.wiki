## Topics:

### 1. [Use WPF BitmapCache on Viewport overlay controls](Use-BitmapCache-on-Viewport-overlay-controls)
### 2. Laptops with Nvidia Optimus (Dual graphics card)(HelixToolkit.SharpDX Only)
Auto adapter selection in EffectsManager does not guarantee to use external Nvidia graphic card for rendering. To make sure using the Nvidia graphic card, add *`static NVOptimusEnabler nvEnabler = new NVOptimusEnabler();`* in *`MainWindow.xaml.cs`* or app startup.
### 3. Using [RenderDoc](https://github.com/baldurk/renderdoc) for SharpDX render profiling
To use RenderDoc, following settings must be set on Viewport3DX. 
```
EnableSwapChainRendering = true;
EnableD2DRendering = false;
```
### 4. [Speed up hit test performance](Speed-up-hit-test)
### 5. Use `EnableSwapChainRendering = true` for best performance if there is no WPF overlapping controls over viewport.
### 6. [Dynamic Geometry3D](Dynamic-Geometry3D-for-Data-Streaming)
### 7. [Material Optimization](Material-Optimization)