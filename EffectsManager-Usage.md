`EffectsManager` contains and handles all shared DirectX resources such as mesh buffers and textures. User must follow rules below to avoid memory leak and unnecessary resource duplication.

### 1. Use EffectsManager per UI thread.
If your application uses multiple UI thread, make sure to create one `EffectsManager` per each UI thread. Do not share `EffectsManager` between different threads.

### 2. Share EffectsManager
If your application contains multiple viewports or open/close viewports repeatly, create only one `EffectsManager` and reuse/share between all viewports to avoid resource duplication and unnecessary resource initialization cost. Make sure to follow the rule No.1 above.

### 3. Properly dispose EffectsManager after usage
Please call `EffectsManager.Dispose()` to release all resources if the `EffectsManager` is no longer needed. If failed to dispose the `EffectsManager`, it causes memory leak. 

Care must be taken if your application opens separate window which contains separate EffectsManager. `Window.Closed` event can be used to dispose the `EffectsManager` when window is closed. Otherwise may causes severe memory leak if window is opened and closed repeatedly.

### 4. It is prefer to have only one EffectsManager per UI thread.
EffectsManager can be shared between multiple Viewports. Prefer to use only one EffectsManager per UI thread to reduce resource duplication.