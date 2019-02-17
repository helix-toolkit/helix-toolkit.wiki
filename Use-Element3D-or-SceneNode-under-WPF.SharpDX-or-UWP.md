HelixToolkit SharpDX `SceneNodes` are implemented under cross platform compatibility. `SceneNodes` are under namespace `HelixToolkit.WPF.SharpDX.Model.Scene` or `HelixToolkit.UWP.Model.Scene`.

`Element3D` is implemented as a `DependencyObject` wrapper on top of `SceneNode`, so it can be used for XAML binding. It comes with the memory and performance cost of the `DependencyProperty` layer (Only affects property updates, not rendering). To get the underlying `SceneNode` from `Element3D`, uses property `Element3D.SceneNode`.

If you prefer code behind instead of using WPF/UWP MVVM model or XAML, you can directly use the `SceneNode` with `SceneNodeGroupModel3D`. 

`SceneNodes` provide less memory foot print and better property update performance since they don't need to go through the WPF/UWP dependency property layer, and also easier to reconstruct the scene with scene nodes. 

### Choose between `Element3D` and `SceneNode`
* If your scene is dynamic or part of the scene is dynamic, use `SceneNode` on dynamic part and `Element3D` on static part.
* Assimp Importer/Exporter currently only support `SceneNodes`. 
* `SceneNode` provides a Tag property, this property can be used to hold custom `ViewModel` and developer can use custom `ViewModel` to manipulate the `SceneNode` properties.
* `SceneNode` itself does not implement `INotifyPropertyChanged`. `SceneNode.Items` is `ReadonlyObservableCollection`, it can be used to bind to `TreeView`. See [FileLoaderDemo](https://github.com/helix-toolkit/helix-toolkit/tree/develop/Source/Examples/WPF.SharpDX/FileLoadDemo) or [CoreDemo](https://github.com/helix-toolkit/helix-toolkit/tree/develop/Source/Examples/SharpDX.Core/CoreTest) for details.
* `SceneNode` is exactly the same under WPF.SharpDX/UWP/Core. If your project needs to be run under multiple platform, use `SceneNode` is the only option.

### `Element3D` and `SceneNode` Basic Mappings
`GroupModel3D` -> `GroupNode`

`MeshGeometryModel3D` -> `MeshNode` + `xxxMaterialCore`

`LineGeometryModel3D` -> `LineNode` + `LineMaterialCore`

`PointGeometryModel3D` -> `PointNode` + `PointMaterialCore`

etc.

### Material Mappings
`PhongMaterial` -> `PhongMaterialCore`

`PBRMaterial` -> `PBRMaterialCore`

etc.