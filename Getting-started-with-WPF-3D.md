Helix Toolkit builds on the 3-D functionality in Windows Presentation Foundation (WPF).  While the functionality of 3-D in WPF may fall short of that needed for complex 3-D gaming engines it does have enough merit to stand on its own.  This toolkit provides a higher level API for working with 3-D in WPF, via a collection of controls and helper classes.   

If you are not familiar with the base functionality of 3-D in WPF, the [MSDN docs](http://msdn.microsoft.com/en-us/library/ms747437(v=vs.110).aspx) may be helpful background information.

**Using the Package Manager Console**
To install HelixToolkit.Wpf, run the following command in the [Package Manager Console](http://docs.nuget.org/docs/start-here/using-the-package-manager-console).  

`PM> Install-Package HelixToolkit.Wpf`

**Using the Nuget UI**

To find HelixToolkit in NuGet, follow these steps:  
	1. Open your project in Visual Studio.  
	2. Right click on the References folder and select “Manage Nuget Packages...” from the context menu.   
**Note:** Should that menu item be missing, you need to install the NuGet package manager. Go to http://nuget.org.  
	3. In the "Manage Nuget Packages" dialog, select "Online" on the right.  
	4. In the search field, enter “HelixToolkit”.  
	5. Select the HelixToolkit.Wpf package and press the Install button.   

### Creating a 3D view

todo: how to create the HelixViewport3D

### Adding lights

dont forget this! otherwise nothing will be visible....

### Adding 3D content

todo: how to add a cube or some other visual3d content