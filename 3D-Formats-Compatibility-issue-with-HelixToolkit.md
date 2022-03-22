### Compatibility issue
Currently Helixtoolkit uses such as `xxxGeometryModel3D/MeshNode/LineNode etc` as part of scene graph to render meshes. All of these classes has its own `ModelTransform`.

However, in most of the 3D formats, mesh and scene node are separated from each other. Each scene node may contain multiple meshes and individual mesh does not have `ModelTransform`. Individual scene node provides the `ModelTransform` for all the meshes attached to it.

In order to overcome this compatibility issue. HelixToolkit will not be able to export `ModelTransform` associated with individual `xxxGeometryModel3D/MeshNode/LineNode etc` at this moment. Developer can add additional `GroupModel/GroupNode` to enclose each `xxxGeometryModel3D/MeshNode/LineNode etc` and do transform on corresponding `GroupModel/GroupNode` instead to avoid this compatibility issue.
