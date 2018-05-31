Overlay controls over viewport will be redrawn by WPF rendering engine if underlying viewport re-rendered. Re-render WPF controls especially for complex controls are expensive. 

To show the performance impact, we can modify the [LightingDemo](https://github.com/helix-toolkit/helix-toolkit/tree/develop/Source/Examples/WPF.SharpDX/LightingDemo) as following:

1. Set `EnableSwapChainRendering = false`, `Grid.ColumnSpan="2"` on Viewport3DX. Then the left control panel will be overlay on top of the viewport. Then run the demo. Write down the FPS.

2. Add bitmap cache like following at the root StackPanel of the left control panel. And run the demo again.
```
<StackPanel.CacheMode>
    <BitmapCache/>
 </StackPanel.CacheMode>
```
My machine is getting around 5fps improvement on using bitmap cache.

Note: Do not over use the BitmapCache. BitmapCache must be carefully placed on certain level of the visual tree, otherwise may have negative impact on performance. Use TimeLine profiling from Visual Studio is a convenient way to profile the WPF rendering performance.

More information about the [BitmapCache](https://docs.microsoft.com/en-us/dotnet/framework/wpf/graphics-multimedia/how-to-improve-rendering-performance-by-caching-an-element), please look up the Microsoft documentation.