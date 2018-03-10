TODO: about the HelixToolkit.Wpf/SharpDX library

## Adding references

### Requirement:
Windows 10. Or Windows 7 with Windows Development Kit 10 (needs d3dcompiler_47.dll from the kit)

For Windows 7. Depends on your program build with X86/X64/AnyCPU, add C:\Program Files (x86)\Windows Kits\10\Redist\D3D\x64 or C:\Program Files (x86)\Windows Kits\10\Redist\D3D\x86 into the system environment path. Or copy corresponding d3dcompiler_47.dll into your program bin folder.

## Laptops with Nvidia Optimus (Dual graphics card)
Auto adapter selection in EffectsManager does not guarantee to use external Nvidia graphic card for rendering. To make sure using the Nvidia graphic card, add `static NVOptimusEnabler nvEnabler = new NVOptimusEnabler();` in `MainWindow.xaml.cs`.

## Creating the 3D view

TODO

## Adding 3D content

TODO