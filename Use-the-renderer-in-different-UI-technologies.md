# Use the renderer in different UI technologies
## Windows.Forms
Here you can simply use the SeeingSharpRendererControl. Drag it onto your UserControl or Form and place it as you like. The control initializes itself automatically when the control is displayed. Ready.. that's it. 
After done so, you can access/change the Scene and Camera directly on the SeeingSharpRendererControl. Do also look at the RenderLoop property because it contains some additional functionalities like Picking, taking Screenshots and such like.

## WPF
Just like the above one exception one thing: You have to use the SeeingSharpRendererElement here, which integrates directly into the rendering process of WPF.

## WinRT
You have two options on WinRT to host Seeing# content:
* Use the SwapChainBackgroundPanel
* Use the SwapChainPanel

Both are equal to the solutions on WPF/WinRT with some small differences. These panels here do both inherit from Grid, so you can place more child control directly on them. If you use SwapChainBackgroundPanel, then please note that this one can only be on the TopLevel location of your Xaml stack! SwapChainPanel came with Windows 8.1 and removed this restriction. All other things work on WinRT just like on the other platforms. 