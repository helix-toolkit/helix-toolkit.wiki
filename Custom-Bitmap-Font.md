`BillboardText3D` uses default Arial font texture and font character map to draw texts. 

To customize the fonts, [BitmapFont](http://www.angelcode.com/products/bmfont/) from AngelCode is used to create and export font texture and font map. And [Cyotek.Drawing.BitmapFont](https://github.com/cyotek/Cyotek.Drawing.BitmapFont) package is used to load font map.

Following export settings must be set before exporting the font texture and font map:

#### Export settings:
##### Presents: White Text with Alpha
##### Texture: Either DDS or PNG

After created both font texture and font map, use following sample code to load the custom font:
```
var font = new BitmapFont();
font.Load(@"Fonts\SegoeScript.fnt"); // Load font map
var texture = LoadFileToMemory(@"Fonts\SegoeScript.dds"); // Load font texture as memory stream
BillboardText = new BillboardText3D(font, texture);
```

Detail example can be found in [BillboardDemo](https://github.com/helix-toolkit/helix-toolkit/tree/develop/Source/Examples/WPF.SharpDX/BillboardDemo).