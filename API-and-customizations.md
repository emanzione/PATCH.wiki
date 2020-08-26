## Use your own downloader
You can implement your own downloader for your Launcher, if needed. Just implement `IDownloader` interface in your own class as following:

```csharp
public sealed class MyDownloader : MHLab.Patch.Core.Client.IO.IDownloader
{
    // The code to implement IDownloader
}
```

then inject it into the Updater/Repairer/PatcherUpdater:

```csharp
// This is taken from Launcher.cs, Initialize method.
_updater = new Updater(_context);
_updater.Downloader = new MyDownloader();
_updater.Downloader.DownloadComplete += DownloadComplete;
_updater.Downloader.ProgressChanged += DownloadProgressChanged;
```

## Use your own logger
You can implement your own logger for your Launcher, if needed. Just implement `ILogger` interface in your own class as following:

```csharp
public sealed class MyLogger : MHLab.Patch.Core.Loggers.ILogger
{
    // The code to implement ILogger
}
```

then inject it into the UpdatingContext:

```csharp
// This is taken from Launcher.cs, Initialize method.
_context = new UpdatingContext(settings, progress);
_context.Logger = new MyLogger();
```
## Checking if an update is available
Normally the Launcher sample script automatically starts the updating process, but for your convenience (and for customization purposes) some methods are exposed.

```csharp
var repairer = new Repairer(_context);
repairer.IsRepairNeeded();
// It will return true if a repair is needed
```

```csharp
var updater = new Updater(_context);
updater.IsUpdateAvailable();
// It will return true if a patch is available
```

Also, the `UpdatingContext` has the `IsDirty` property: you can check if it is set on true. If it is, a restart is recommended.

> ### Warning
> If you call those methods before the UpdatingContext's `Initialize` call, you will get an exception.

## Inspecting UpdatingContext
You may be interested in knowing some information from the updating context, so you can show additional information or monitor what is happening under the hood.

```csharp
_context.CurrentVersion; // It contains the current local version. Useful if you want to display the current version.
_context.PatchesPath; // It contains the shortest path for patches that needs to be applied to pull the latest version.
_context.BuildsIndex; // It contains the metadata for builds on your server.
_context.PatchesIndex; // It contains the metadata for patches on your server.
_context.ExistingFiles; // It contains the metadata of all local tracked files.
_context.CurrentBuildDefinition; // It contains the metadata of the current version.
_context.CurrentUpdaterDefinition; // It contains the metadata of the updater.
```

> ### Warning
> If you inspect those properties before the UpdatingContext's `Initialize` call, you will get wrong/empty data.

## Update steps
You can queue your custom update steps in the PATCH's updating pipeline. The `UpdatingContext` exposes the `RegisterUpdateStep` method. It accepts an `IUpdater` (`PatchUpdater`, `Repairer` and `Updater` are all `IUpdater` and are all queued in the updating pipeline).

```csharp
public sealed class MyUpdaterStep : IUpdater
{
   // The code to implement IUpdater
}

_context.RegisterUpdaterStep(new MyUpdaterStep());
```

You can find the sample usage in `Launcher.cs` and `LauncherUpdater.cs`, in `Initialize` method.

Remember that the order matters when you register an IUpdater: it is the same order they will execute. All steps are executed when you call `_context.Update()`.

You can also register to the `PerformedStep` event on `_context.Runner.PerformedStep`. It is executed every time a step in the pipeline completes.
