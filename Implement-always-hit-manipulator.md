Sometimes model manipulator is inside the model and you still want to manipulate the model, there is no way to do it since viewport3dx always sort the hit test by distance and nearest model is blocking the manipulator. 

Following are two simple solutions:

#### 1. Disable the hit test for the model your manipulating. Simply set `IsHitTestVisible=false`.

#### 2. Implement an always hit manipulator. An example is implemented in `CrossSectionPlaneManipulator3D` in [CrossSectionDemo](https://github.com/helix-toolkit/helix-toolkit/tree/develop/Source/Examples/WPF.SharpDX/CrossSectionDemo). 
Usually the manipulator is composed with several models. Create a custom always hit group node, and override the OnHitTest functions. Set the hit distance to near zero value for all the manipulator models got hit inside this manipulator. This allows the sorting always move the manipulator models in front of other blocking models. 

Note: the order is also important for all the manipulator models that are got hit, so you need sort all the manipulator model hit results by their distance first and assign the near zero value by their orders with small increment.