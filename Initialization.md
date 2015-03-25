# Initialization
There are two things that must be initialized before we can display any 3d graphics using FrozenSky. The first one is the global FrozenSkyApplication object. This one is like a baseline for all FrozenSky components and manages things like all bootstrappers, application services, automatic type search, singletons and such like. The second global object that we have to initialize is the GraphicsCore. Just like it sounds, this one is the core component of the Graphics Engine and manages available graphics devices and the rendering loop.

Here you see the Coding for a WPF application:
```csharp
public partial class App : Application
{
    protected override void OnStartup(StartupEventArgs e)
    {
        base.OnStartup(e);

        // Default initializations
        FrozenSkyApplication.InitializeAsync(
            Assembly.GetExecutingAssembly(),
            new Assembly[]{
                typeof(GraphicsCore).Assembly
            },
            new string[0]).Wait();
        GraphicsCore.Initialize(TargetHardware.Direct3D11, false);
    }

    protected override void OnActivated(EventArgs e)
    {
        base.OnActivated(e);
    }
}
´´´