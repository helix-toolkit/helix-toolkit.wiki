Create a WPF project in Visual Studio. Install `HelixToolkit.Wpf.SharpDX` through nuget.

### Add Viewport3DX to XAML

#### 1. Add `HelixToolkit.Wpf.SharpDX` namespace into XAML.
```
xmlns:hx="http://helix-toolkit.org/wpf/SharpDX"
```
#### 2. Add Viewport3DX into a Grid.

```
<Grid>
    <hx:Viewport3DX>
    </hx:Viewport3DX>
</Gird>
```

#### 3. Create a view model with EffectsManager and Camera.
EffectsManager is used to manage all graphics related resources. Usage please refer to [EffectsManager-Usage](https://github.com/helix-toolkit/helix-toolkit/wiki/EffectsManager-Usage).

```
using HelixToolkit.Wpf.SharpDX;

public class ViewModel
{
   public EffectsManager EffectsManager {get;}

   public Camera Camera {get;}

   public ViewModel()
   {
        EffectsManager = new EffectsManager();
        Camera = new PerspectiveCamera { 
                Position = new Point3D(3, 3, 5), 
                LookDirection = new Vector3D(-3, -3, -5), 
                UpDirection = new Vector3D(0, 1, 0),
                NearPlaneDistance = 0.1,
                FarPlaneDistance = 50000
            };
   }
}
```

#### 4. Binds Viewport3DX to EffectsManager

Make sure to assign the view model to your view.

```
<Grid>
    <hx:Viewport3DX EffectsManager="{Binding EffectsManager}"
                    Camera="{Binding Camera}">
    </hx:Viewport3DX>
</Gird>
```
If you run your project, you should see a ViewCube at the bottom right corner of the Viewport.
