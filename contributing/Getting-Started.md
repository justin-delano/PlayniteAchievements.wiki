This page is for external contributors: it covers building the plugin, loading it in Playnite, running the tests, and the branch and pull request workflow.

## Prerequisites

You need Windows, Visual Studio 2022 (or the MSBuild tools) with the .NET Framework 4.6.2 targeting pack, and a local Playnite installation.
The project is an old-style `.csproj` with `packages.config`, targets .NET Framework 4.6.2, uses `LangVersion` `preview`, and references PlayniteSDK 6.14.0.

## Building

Clone the repository, then restore packages with either command from the repository root:

```cmd
nuget restore source/PlayniteAchievements.sln
msbuild source/PlayniteAchievements.csproj -t:Restore -p:RestorePackagesConfig=true
```

Build a Debug configuration for local testing:

```cmd
msbuild source/PlayniteAchievements.csproj -t:Clean,Build -p:Configuration=Debug
```

You can also open `source/PlayniteAchievements.sln` in Visual Studio and build from there.

## Loading in Playnite (Developer mode)

You do not need to pack a `.pext` for every change. Playnite can load an extension directly from its build directory in Developer mode.

1. In Playnite, go to Settings > Advanced.
2. Enable Developer mode.
3. Under the Developer mode settings, load the unpacked extension, or symlink/copy your `source/bin/Debug` folder into Playnite's `Extensions` directory.
4. Restart Playnite to pick up your changes.

The plugin writes its own log (`playniteachievements.log`) in its folder under Playnite's `ExtensionsData` directory; check it when diagnosing crashes.

## Packing a release

Build the Release configuration and pack from `bin\Release` only, using Playnite's `Toolbox.exe` from your Playnite installation directory:

```cmd
msbuild source/PlayniteAchievements.csproj -t:Clean,Build -p:Configuration=Release
Toolbox.exe pack "source\bin\Release" "out"
```

Release emits no `.pdb` or reference `.xml` files, so the `.pext` contains only what runs.
Never pack `bin\Debug`.

## Tests

The test project is `tests/PlayniteAchievements.Tests`, an SDK-style project targeting net462 with MSTest 3.6.4.
Run it with `dotnet test tests/PlayniteAchievements.Tests`.
It links source files directly through `<Compile Include="..\..\source\..." Link="..." />` entries rather than referencing the plugin project, so a new source file that a test needs must get its own `Compile Include ... Link` entry in the test `.csproj`.
Its `HintPath` references point into `source/packages`, so restore the plugin's packages before running the tests.

## Localization

Edit only `source/Localization/en_US.xaml`; Crowdin syncs every other locale file.
Reuse an existing `LOCPlayAch_*` key before adding a new one, and never edit translated locale files by hand.

## Contribution workflow

1. Fork the repository and clone your fork.
2. Branch off `dev` with a name of the form `<issue-number>-<short-description>`, for example `git checkout dev && git checkout -b 42-add-xbox-provider`.
3. Make your changes; for a new provider or definitions source, see [Adding Providers](https://github.com/justin-delano/PlayniteAchievements/wiki/Adding-Providers).
4. Commit with conventional messages that reference the issue, for example `feat: add Xbox provider (#42)`.
5. Open a pull request against `dev` whose body includes `closes #42` so the issue closes on merge.
