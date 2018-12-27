HelixToolkit SharpDX SceneNodes are implemented under cross platform compatibility. SceneNodes are under namespace `HelixToolkit.WPF.SharpDX.Model.Scene` or `HelixToolkit.UWP.Model.Scene`.

If you prefer code behind instead of using WPF/UWP MVVM model or XAML, you can directly using the scene node with `SceneNodeGroupModel3D`. 

Scene nodes provide less memory foot print and better property update performance since they don't need to go through the WPF/UWP dependency property layer, and also easier to reconstruct the scene with scene nodes.