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
}
```
As you see here, we give some Assemblies to the FrozenSkyApplication objects. FrozenSky needs these objects for internal type queries. The bad thing here is the synchronous Wait call. I use this one because we must have all things initialized before the first 3d-view opens. Clearly, not the best solution for WPF, but for now it does its Job. 

__Note__: Using GraphicsCore.Initialize you can tell FrozenSky which hardware we want to run on and whether the debug mode is active or not.

Initialization for Win.Forms looks just like the code above. On WinRT things look a bit different because there we can use the async-await pattern correctly. Just read the next sample code.
```csharp
    public sealed partial class App : Application
    {
        public App()
        {
            this.InitializeComponent();
        }

        protected override async void OnLaunched(LaunchActivatedEventArgs e)
        {
            // Initialize application and graphics
            Exception initException = null;
            if (!FrozenSkyApplication.IsInitialized)
            {
                await FrozenSkyApplication.InitializeAsync(
                    this.GetType().GetTypeInfo().Assembly,
                    new Assembly[]
                    {
                        typeof(FrozenSkyApplication).GetTypeInfo().Assembly,
                        typeof(GraphicsCore).GetTypeInfo().Assembly
                    },
                    new string[] { e.Arguments });
                try
                {
                    GraphicsCore.Initialize(
                        TargetHardware.Direct3D11,
                        false);

#if WINDOWS_APP
                    // Force high texture quality on tablet devices
                    foreach(EngineDevice actDevice in GraphicsCore.Current.LoadedDevices)
                    {
                        if (actDevice.IsSoftware) { continue; }
                        actDevice.Configuration.TextureQuality = TextureQuality.Hight;
                    }
#endif
                }
                catch (Exception ex) 
                {
                    initException = ex;
                }
            }

            // Create the main game page and associate it withe the main window
            if (initException == null)
            {
                MainGamePage gamePage = new MainGamePage();
                Window.Current.Content = gamePage;
            }
            else
            {
                ExceptionInfo exInfo = new ExceptionInfo(initException);

                DummyPage exceptionPage = new DummyPage();
                exceptionPage.DataContext = exInfo;
                Window.Current.Content = exceptionPage;
            }

            // Ensure that the main window is activated
            Window.Current.Activate();
        }
    }
```
