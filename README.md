# Word Puzzle, running in the browser with Mauneo

[Word Puzzle](https://github.com/dotnet/maui-samples/tree/main/10.0/Apps/WordPuzzle) is the .NET MAUI word puzzle sample from Microsoft (MIT): a sliding-tile puzzle that spells .NET MAUI ROCKS.
This repository is the same app, moved to **.NET 11 / .NET MAUI 11.0.0**, with one extra project that serves it
as a website through [Mauneo](https://mauneo.com). The pages, XAML and C# are the original ones: the
browser gets real HTML rendered on the server, and every tap runs the app's own code.

**Try it live:** https://live.mauiweb.appmare.com/wordpuzzle (also in the [Mauneo live gallery](https://mauneo.com/gallery.html)'s Samples section).

| Desktop width | Phone width |
| --- | --- |
| ![Desktop](docs/wordpuzzle-desktop.png) | ![Phone](docs/wordpuzzle-phone.png) |

## Run it

Requirements: the .NET 11 SDK and the .NET MAUI 11 workload (`dotnet workload install maui`).

```bash
dotnet run --project src/WordPuzzle.Web
```

Open <http://localhost:5328>. Mauneo is free on localhost, `.local`, `.test` and private hosts; a public
domain needs a licence (see the [pricing](https://mauneo.com)).

The phone and desktop heads are still there: `src/WordPuzzle` targets `net11.0-android`, `net11.0-ios` and
`net11.0-maccatalyst` (and Windows on Windows) as before.

### In the browser, with no server (preview)

`src/WordPuzzle.Browser` publishes the same app as plain web files: its C# becomes JavaScript and runs in the visitor's
browser. It is one project file; the app itself has no change for it. You also need [Node.js](https://nodejs.org) 22 or
later, on the computer that builds.

```bash
cd src/WordPuzzle.Browser
dotnet run                  # http://localhost:5290
dotnet publish -c Release   # the site: bin/Release/net11.0/publish/wwwroot
```

It uses [AppMare.Mauneo.Maui.Browser](https://www.nuget.org/packages/AppMare.Mauneo.Maui.Browser) 1.4.2-preview.5. Which of the two
to choose: [Mauneo's documentation](https://mauneo.com/docs.html#browser).

## What changed from the original

1. **`Directory.Build.props`** — `MauiVersion` 11.0.0, `DotNetVersion` 11.0.0.
2. **`src/WordPuzzle/WordPuzzle.csproj`** — targets moved from `net10.0-*` to `net11.0-*` and a plain `net11.0` target added (built as a library, so the web host can reference it).
3. **`src/WordPuzzle/GameSquare.cs` and `MainPage.xaml.cs`** — two sizes were only defined for Android, iOS, Windows and Mac Catalyst; an `#else` gives other platforms (the web) the desktop values.
4. **`src/WordPuzzle/MauiProgram.cs`** — `CreateMauiApp` takes an optional `Action<MauiAppBuilder>` so a host can add
   its own setup. The phone heads call it with no argument, as before.
5. **`src/WordPuzzle.Web/`** (new) — an empty ASP.NET Core project with the `AppMare.Mauneo.Maui` package and one line in
   `Program.cs`:

   ```csharp
   app.MapMauneo(() => MauiProgram.CreateMauiApp(b => b.UseMauneo()));
   ```

   plus an item group that copies the app's `Resources/` (fonts, images) next to the web host.

## More samples

All the samples, questions and bug reports are in [Mauneo: web support for .NET MAUI](https://github.com/appmare/Mauneo-Maui-Web).

## Licence

The sample is MIT, © Microsoft (see [LICENSE](LICENSE)); the original readme is kept as
[README.upstream.md](README.upstream.md) when there was one. The web host project added here is MIT too.
Mauneo itself is a commercial package by [AppMare](https://appmare.com), free for local development.
