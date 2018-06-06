State resources include `RasterizationState`, `BlendState`, `SamplerState` and `DepthStencilState`. 

All states are wrapped with their own state proxy class. Each state proxy includes an internal reference counter. Once user call `EffectsManager.StatePoolManager.Register(Description)`, the state pool will return a new state proxy or a existing state proxy if already exists. Existing state proxy reference count will be incremented by 1. Each dispose call will decrement the reference counter by 1. Once reference counter reaches 0, the internal State resource will be released and the proxy will be removed from the state pool.

Texture resources are managed the same as states. User can use `EffectsManager.TextureManager.Register(Stream)` to load texture views. Textures are managed by `ShaderResourceViewProxy`. Internal reference counter is also used for texture resource sharing. 

For both state proxies and texture proxy, user must manually call dispose if the proxy object is no longer used in custom render core. However, if user is using `DisposeObject.Collect(StateProxy)` during state registration in custom render core, the dispose can be called automatically inside render core `Detach`. 

To avoid calling dispose multiple times on same object(this causes incorrect reference count), it is recommended to use `RemoveAndDispose(ref proxyObject)` if the proxy needs to be replaced. And also override the `OnDetach` function and to set all proxy objects to null.

For more details, please refer to the render core implementation under [RenderCore](https://github.com/helix-toolkit/helix-toolkit/tree/develop/Source/HelixToolkit.SharpDX.Shared/Core).