Roughness/Metallic/AmbientOcclusion (RMA) Map specifies each factors in RGB channel.
R Channel: AmbientOcclusion
G Channel: Roughness
B Channel: Metallic

To merge separated Roughness/Metallic/AmbientOcclusion maps into single RMA map, please refer to this [Tutorial](http://gimpchat.com/viewtopic.php?f=8&t=12345) using GIMP.

PBR material has separate MetallicFactor/RoughnessFactor/AmbientOcclusionFactor properties. When using RMA map, actual factors per pixel are calculated as following:
```
Actual Metallic Factor = max(MetallicFactor, Metallic from RMA map)
Actual Roughness Factor = max(RoughnessFactor, Roughness from RMA map)
Actual AmbientOcclusion Factor = min(AmbientOcclusionFactor, AmbientOcclusion from RMA map)
```
For example, if you only needs Ambient Occlusion Map, set Metallic and Roughness channels to 0. This setting will allow to use the Metallic and Roughness in Material properties instead of the RMA map.