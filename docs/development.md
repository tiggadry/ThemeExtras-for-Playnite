# Development

## Requirements

- Windows with Visual Studio MSBuild and the .NET Framework 4.6.2
  targeting components.
- The legacy project dependencies restored through NuGet.
- Playnite SDK/reference assemblies available to the project. Build
  compatibility depends on local Playnite files as well as the SDK
  package.
- The PlayniteCommon Git submodule at
  `extern\PlayniteCommon\PlayniteCommon.csproj` (relative to the
  repository root). If it is missing in a fresh clone, initialize it with
  `git submodule update --init --recursive` from the repository root.
  Preserve any intentional local changes in the submodule before updating it.

This repository uses a non-SDK project format. Keep the existing project
and target framework; do not migrate to SDK-style or require a newer .NET
runtime without a separate compatibility decision.

## Build

Run the following from the repository root in a Visual Studio Developer
PowerShell or another shell where `msbuild` is available:

```powershell
msbuild source\Extras.sln /restore /p:Configuration=Release
```

The solution builds the project and restores its NuGet package references,
including PlayniteSDK 6.18.0 and Newtonsoft.Json 13.0.4. The project targets
.NET Framework 4.6.2.

The current post-build event calls:

```text
C:\Playnite\Playnite\Toolbox.exe pack
```

If Playnite is installed elsewhere, the post-build event's absolute path
must be adjusted for the local machine. Avoid committing a
machine-specific path change. A successful build also needs the external
Playnite files referenced by the project.

Build output and the generated Playnite package are placed beneath
`source\bin`. Build products are ignored by Git.

## Add or change source files

The project is not SDK-style and does not automatically include every new
source file. Add new `.cs` and XAML files explicitly to `source\Extras.csproj`
using the matching existing `Compile` or `Page` item conventions. Preserve
the existing project references and optional-extension design.

## Local verification

Test in a Playnite installation or profile that is safe to modify. The
fork retains the upstream Addon ID and runtime plugin ID, so installing it
can replace the upstream plugin; they are not side-by-side installations.
Portable or custom Playnite installations may use a different
`ConfigurationPath`.

For runtime changes, verify the affected setting, theme view, game-menu
action, and behavior when related optional extensions are absent. Review
Playnite logs for errors. For documentation-only changes, check relative
Markdown links and run `git diff --check`.

See [architecture.md](architecture.md) for component responsibilities
and [integrations.md](integrations.md) for optional extension contracts.
