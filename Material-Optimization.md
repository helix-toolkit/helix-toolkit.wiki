#### 1. Share Material If Possible.
Each material creates its own internal material variables to upload resources into the GPU. If multiple geometry models are using same material, it is prefer to only create one material and shares (bind to the same material object) between these geometry models.

Due to WPF framework limitation, material must be created in UI thread or it needs to be freezed before passing back to UI thread. Do not share same material object cross different UI thread if your application uses multiple UI thread.

Be careful when using such as HelixToolkit.Wpf.SharpDX.PhongMaterials static class to get predefined material. Each returned material is an new object. And make sure to use `Material M {get;} = PhongMaterials.Red;` instead of `Material M {get{return PhongMaterials.Red;}}` when define your readonly property. The later one may potentially create many duplicate materials.

#### 2. Share Material Texture If Possible
Material Texture Pool uses texture stream as Dictionary Key when creating texture resource. Sharing texture stream across multiple materials avoids redundant texture resource creation.