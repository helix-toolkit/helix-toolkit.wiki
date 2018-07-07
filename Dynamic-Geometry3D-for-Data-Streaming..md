Geometry3D by default is using Immutable buffer for vertices/indices while passing data into GPU. Immutable buffer is disposed and recreated each time geometry data has been changed.

If your application frequently changes the vertices locations or indices such as streaming a point cloud or mesh data, using dynamic buffer can avoid unnecessary buffer disposing and recreation.

To use dynamic buffer, set `Geometry3D.IsDynamic = true` before setting the geometry3D into the model(Before setting the binding property in your ViewModel or setting `GeometryModel3D.Geometry = Geometry3D`. This setting will create dynamic buffer for this geometry.

To properly update this geometry using dynamic buffer, developer must only update the properties in existing Geometry3D instead of create a new one. Such as following:
```
Geometry3D.Positions = NewPositions;
Geometry3D.Indices = NewIndices;
Geometry3D.TextureCoordinates = NewCoords;
```

[DynamicTextureDemo](https://github.com/helix-toolkit/helix-toolkit/tree/develop/Source/Examples/WPF.SharpDX/DynamicTextureDemo) is using this technique to upload new data into existing geometry.

Note: If you pass a new geometry3D into the GeometryModel3D, all buffers will be recreated. 