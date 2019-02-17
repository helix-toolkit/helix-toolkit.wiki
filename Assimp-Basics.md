Assimp importer/exporter is based on Assimp.Net. Currently only supports Helixtoolkit SharpDX based implementation.

Importer/Exporter currently supports `SceneNode` based scene graph, includes `MeshNode`, `PointNode`, `LineNode`, `BoneSkinMeshNode` and `GroupNode`. 

Supported Materials include BlinnPhong(Flat), PBR, VertexColor.

Animation import supports Node based Key Frame animation and Node based Bone Skinned animation.

### Transform Matrix
Most of the modeling tools are exported transform matrix as Column Major, Assimp Importer assumes the import Matrix is Column Major by default and automatically transpose to Row Major during import for Helixtoolkit to use. Same as for Exporter, Row Major Matrix from Helixtoolkit will be automatically transpose to Column Major during exporting.

If you know your model contains Row Major Matrix, make sure to set 
`Importer.Configuration.IsSourceMatrixColumnMajor = false`. 

Similarly, if you want to export model with Row Major Matrix, you need to set 
`Exporter.Configuration.ToSourceMatrixColumnMajor = false`.

### Demos
Currently there are two demos are available. 
1. [CoreDemo](https://github.com/helix-toolkit/helix-toolkit/tree/develop/Source/Examples/SharpDX.Core/CoreTest) for SharpDX.Core.
2. [FileLoadDemo](https://github.com/helix-toolkit/helix-toolkit/tree/develop/Source/Examples/WPF.SharpDX/FileLoadDemo) for WPF.SharpDX.