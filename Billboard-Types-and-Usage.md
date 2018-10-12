Each billboard geometry3D require a texture and a list of texture coordinates for each billboard to render with. Below are detail explanation on different billboard geometry3D.

1. [BillboardText3D](https://github.com/helix-toolkit/helix-toolkit/blob/develop/Source/HelixToolkit.SharpDX.Shared/Model/Geometry/BillboardText3D.cs)

`BillboardText3D` uses a predefined character texture and character map to generate a set of texture coordinates for each character in each text string from `BillboardText3D.TextInfo` collection. `BillboardText3D` provides simple way to render a set of texts without updating the texture. However it limits the font style/sizes and languages since the character texture is predefined.

More info on how to generate and use custom character texture can be found on [Custom Bitmap Font for BillboardText3D](Custom-Bitmap-Font).

***

2. [BillboardSingleText3D](https://github.com/helix-toolkit/helix-toolkit/blob/develop/Source/HelixToolkit.SharpDX.Shared/Model/Geometry/BillboardSingleText3D.cs)

`BillboardSingleText3D` creates text texture on the fly by using `Direct2D`. Each time user set a new `TextInfo`, the texture is rebuilt automatically. `BillboardSingleText3D` only supports single `TextInfo`, but it has much more flexibility on creating different font styles and text languages. And it also creates much higher quality text texture based on text size.

***

3. [BillboardSingleImage3D](https://github.com/helix-toolkit/helix-toolkit/blob/develop/Source/HelixToolkit.SharpDX.Shared/Model/Geometry/BillboardSingleImage3D.cs)

`BillboardSingleImage3D` is used to render a single image texture.

***

4. [BillboardImage3D](https://github.com/helix-toolkit/helix-toolkit/blob/develop/Source/HelixToolkit.SharpDX.Shared/Model/Geometry/BillboardImage3D.cs)

`BillboardImage3D` is used to render sub images/sprites from a merged single large texture. User defines each sub image texture coordinates by `ImageInfo` and adds them into `BillboardImage3D.ImageInfos`.

***

5. #### `TextInfoExt` and text batching.

Due to drawbacks on `BillboardSingleText3D` and `BillboardText3D`. A [Image Packer](https://github.com/helix-toolkit/helix-toolkit/tree/develop/Source/HelixToolkit.SharpDX.Shared/Utilities/ImagePacker) and `TextInfoExt` has been integrated into HelixToolkit v2.5.0.

`Image Packer` is used to merge a set of small textures into a single big texture. We can create a set of `TextinfoExt` with different text strings with variety of font styles and text languages. Then `Image Packer` processes a set of `TextInfoExt` and generate a merged texture. This merged texture contains all sub textures required to render this set of `TextInfoExt`s. Finally, `ToBillboardImage3D` extension method is used to create a `BillboardImage3D` with corresponding texture and image infos.

All billboard examples can be found in [BillboardDemo](https://github.com/helix-toolkit/helix-toolkit/tree/develop/Source/Examples/WPF.SharpDX/BillboardDemo);


