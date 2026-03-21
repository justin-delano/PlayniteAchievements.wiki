# Getting Started

Welcome to the Playnite Achievements plugin! Whether you're looking to fix a bug, add a feature, or improve documentation, this guide will help you get your local environment set up so you can start contributing.

## Prerequisites

To build and test the plugin locally, you will need:
- **Windows OS**
- **Visual Studio 2022** (or MSBuild tools) with **.NET Framework 4.6.2** support.
- **Playnite** installed locally.

## Building the Plugin

This project targets .NET Framework 4.6.2 and uses MSBuild. The solution and project files are located in the `source/` directory.

You can build using Visual Studio by opening `source/PlayniteAchievements.sln`, or you can use the command line via the Developer Command Prompt for Visual Studio:

```cmd
# 1. Restore NuGet packages
msbuild "source/PlayniteAchievements.csproj" -t:Restore

# 2. Clean and Build (Debug)
msbuild "source/PlayniteAchievements.csproj" -t:Clean,Build -p:Configuration=Debug
```

## Testing Locally (Developer Mode)

You don't need to rebuild via the Toolbox for every small change. Playnite allows you to directly load extensions from their build directory in **Developer mode**.

1. In Playnite, go to **Settings > Advanced**.
2. Check the box for **"Developer mode"**.
3. Under the Developer mode settings, look for the option to load unpacked extensions, or symlink/copy your `source/bin/Debug` folder into your Playnite `Extensions` directory.
4. Restart Playnite to see your changes. 

Logs can be viewed in your Playnite extensions log file if you run into crashes. 

## Packing a Release

To share the extension or generate a `.pext` file, you need to use Playnite's `Toolbox.exe` utility (located in your Playnite installation directory):

```cmd
# Usage: Toolbox.exe pack <build directory> <output directory>
Toolbox.exe pack "source\bin\Debug" "out"
```

This will produce a `.pext` file in your `out` folder, which can be dragged and dropped into Playnite for installation.

## First Contribution Workflow

1. **Fork the Repository** to your own GitHub account.
2. **Clone your branch locally**: `git clone https://github.com/YOUR-USERNAME/PlayniteAchievements.git`
3. **Create a topic branch**: `git checkout -b feature/my-new-feature` or `bugfix/my-bug-fix`
4. **Make your changes**. If you are building a new provider or data source, see the [Adding Providers](https://github.com/justin-delano/PlayniteAchievements/wiki/Adding-Providers) guide.
5. **Commit and Push**: Keep your commit messages clear and descriptive.
6. **Open a Pull Request** against the main repository. 
