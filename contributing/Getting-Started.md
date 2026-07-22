# Getting started

This guide covers setting up a local environment to build, run, and contribute to the plugin.

## Prerequisites

To build and test the plugin locally, you will need:
- Windows
- Visual Studio 2022 (or the MSBuild tools) with .NET Framework 4.6.2 support
- Playnite installed locally

## Building the plugin

The project targets .NET Framework 4.6.2 and uses MSBuild. The solution and project files are in the `source/` directory.

Build from Visual Studio by opening `source/PlayniteAchievements.sln`, or from the command line in the Developer Command Prompt for Visual Studio:

```cmd
# 1. Restore NuGet packages
msbuild "source/PlayniteAchievements.csproj" -t:Restore

# 2. Clean and Build (Debug)
msbuild "source/PlayniteAchievements.csproj" -t:Clean,Build -p:Configuration=Debug
```

## Testing locally (Developer mode)

You do not need to pack a `.pext` for every change. Playnite can load an extension directly from its build directory in Developer mode.

1. In Playnite, go to Settings > Advanced.
2. Enable Developer mode.
3. Under the Developer mode settings, load the unpacked extension, or symlink/copy your `source/bin/Debug` folder into Playnite's `Extensions` directory.
4. Restart Playnite to pick up your changes.

The plugin writes its own log (`playniteachievements.log`) in its folder under Playnite's `ExtensionsData` directory; check it when diagnosing crashes.

## Packing a release

To share the extension or generate a `.pext` file, use Playnite's `Toolbox.exe` utility (in your Playnite installation directory):

```cmd
# Usage: Toolbox.exe pack <build directory> <output directory>
Toolbox.exe pack "source\bin\Debug" "out"
```

This produces a `.pext` file in your `out` folder, which can be dragged and dropped into Playnite to install.

## First contribution workflow

1. Fork the repository to your own GitHub account.
2. Clone your fork: `git clone https://github.com/YOUR-USERNAME/PlayniteAchievements.git`
3. Create a branch off `dev` named `<issue-number>-<short-description>` (no forward slashes), for example `git checkout dev && git checkout -b 42-add-xbox-provider`.
4. Make your changes. If you are building a new provider or data source, see the [Adding Providers](https://github.com/justin-delano/PlayniteAchievements/wiki/Adding-Providers) guide.
5. Commit with clear, conventional messages that reference the issue (for example `feat: add Xbox provider (#42)`).
6. Open a pull request against the `dev` branch.
