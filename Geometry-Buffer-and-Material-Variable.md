Geometry buffer is pooled using `GeometryBufferManager`. Geometry buffer key is define as double keyed `[Geometry3D, BufferType]`. User can specify different `BufferType` on overriding `IGeometryBufferModel GeometryNode::OnCreateBufferModel(Guid modelGuid, Geometry3D geometry)` and use `EffectsManager.GeometryBufferManager.Register<BufferType>(modelGuid, geometry)` to register custom buffer types.

Geometry buffer is reference counted. Make sure to use `Collect(buffer); RemoveAndDispose(ref buffer);` pattern. More details, please refer to `GeometryNode` implementation.

Material Variable handles material variable assignment and texture bindings. Material variable is pooled in MaterialVariablePool. Each material variable is double keyed `[MaterialCore.Guid, RenderTechnique.Guid]`. 

Material variable is also reference counted. Make sure to use `Collect(buffer); RemoveAndDispose(ref buffer);` pattern. More details, please refer to `MaterialGeometryNode` implementation.