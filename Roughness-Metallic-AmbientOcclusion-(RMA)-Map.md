Roughness/Metallic/AmbientOcclusion (RMA) Map specifies each factors in RGB channel. _(glTF2 standard)_

* R Channel: AmbientOcclusion
* G Channel: Roughness
* B Channel: Metallic

To merge separated Roughness/Metallic/AmbientOcclusion maps into single RMA map, please refer to this [Tutorial](http://gimpchat.com/viewtopic.php?f=8&t=12345) using GIMP.

PBR material has separate MetallicFactor/RoughnessFactor/AmbientOcclusionFactor properties. When using RMA map, actual factors per pixel are calculated as following:
```
Actual Metallic Factor = MetallicFactor * Metallic from RMA map B channel
Actual Roughness Factor = RoughnessFactor * Roughness from RMA map G channel
Actual AmbientOcclusion Factor = AmbientOcclusionFactor * AmbientOcclusion from RMA map R channel
```
For example, if you only needs Ambient Occlusion Map, set Metallic and Roughness channels to 0. This setting will allow to use the Metallic and Roughness in Material properties instead of the RMA map.