### 1. EffectsManager

Most of resources are managed by EffectsManager. EffectsManager contains all the device resources.
It also Contains multiple separate resource pools for resource sharing and reuse, including `ShaderManager`, `ConstantBufferPool`, `StateManger`, `GeometryBufferManager`, `MaterialTextureManager`.

EffectsManager is responsible for final resource release and cleanup. Once user call `EffectsManager.Dispose`, EffectsManager will first call all attached viewports to detach all models through `OnDisposeResources` event. Then it cleans up all resources it contains inside all managers then finally dispose the device resource.