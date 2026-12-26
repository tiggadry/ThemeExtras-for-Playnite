# Architecture

## Extension entry point

The extension is declared in `source/extension.yaml`:

- Name: `ThemeExtras`
- Type: `GenericPlugin`
- Module: `Extras.dll`
- Original extension ID: `felixkmh_Extras_Plugin`

The current fork's runtime plugin ID is:

```text
d2039edd-78f5-47c5-b190-72afef560fbe
```

The upstream 1.4.4 installer metadata declares Playnite API 6.4.0; its
release notes identify that compatibility line as Playnite 10 or newer.
The current fork source references PlayniteSDK 6.18.0 and targets .NET
Framework 4.6.2. The SDK package version is not a verified minimum runtime
version; see [development.md](development.md).

`ThemeExtras` initializes settings, discovers extended theme manifests,
registers custom elements and converters, restores persistent theme files
when enabled, and creates the banner cache.

## Main components

| Component | Responsibility |
|---|---|
| `ThemeExtras` | Playnite plugin entry point and lifecycle |
| `ExtrasSettings` | Settings, commands, and optional menu integrations |
| `ExtendedTheme` | Theme manifest loading, persistence, and backups |
| `ThemeExtrasManifest` | Model for `themeExtras.yaml` |
| `BannerCache` | Runtime banner lookup and invalidation |
| `DirectoryBannerProvider` | User-provided banner overrides |
| `MergedDictionary` | Combines values from multiple banner providers |
| `Controls/` | XAML controls exposed to themes |
| `Converters/` | XAML value converters exposed by the plugin |

The registered custom element names are `SettableCompletionStatus`,
`SettableFavorite`, `SettableHidden`, `SettableUserScore`, `UserRating`,
`CommunityRating`, `CriticRating`, `CompletionStatusComboBox`, `Banner`,
`BannerData`, `Links`, and `EditableTags`. Each name is registered with
suffixes `1` and `2` as well as the unsuffixed name. See the
[theme-author guide](theme-author-guide.md) for XAML examples.

`MediaElementControls` exists as a control class, but it is not included in
the current `AddCustomElementSupport` element list. Do not rely on it as a
registered ThemeExtras custom element unless that registration is added
and tested.

The plugin also registers URL-icon, power, inverse, multiply, divide,
smoothing, and corner-radius converters for theme use.

## Theme manifest

`ExtendedTheme` looks for `themeExtras.yaml` alongside a theme's regular
manifest. The manifest model declares:

- `ThemeId`
- `Recommendations`
- `PersistentPaths`
- `PersistentResources`
- `DefaultBannerPath`
- `BannersBySpecIdPath`
- `BannersByPluginIdPath`
- `BannersByPlatformNamePath`
- `BannersBySourceNamePath`
- `BannerDecodeHeight`
- `WebsiteIconsPath`

Theme-relative paths are resolved against the theme root. Missing optional
manifest values are allowed; features depending on them are simply not
configured.

`ThemeId` and `Recommendations` are present in the model, but no active
consumer for either was found in the current fork. Do not rely on either
field to affect runtime behavior until a consumer is implemented.

`PersistentResources` is also present in the model and settings, but
resource persistence is not implemented: `ExtendedTheme.GetResources`
returns an empty dictionary and `SetResources` currently performs no work.
Only `PersistentPaths` should be treated as an operational persistence
feature.

Banner file names are resolved from the relevant platform specification ID,
platform name, plugin ID, or source name. Website icon files are resolved
from the target domain or subdomain. PNG and JPG are supported for all
banner categories; ICO is additionally accepted for platform-name,
plugin-ID, and source-name banners, but not platform-specification banners.

## Banner providers and precedence

The cache combines the current theme's provider with the user override
provider. The path below assumes the standard non-portable Playnite
configuration directory; portable and custom installations use Playnite's
`ConfigurationPath` instead:

```text
%AppData%\Playnite\ExtensionsData\d2039edd-78f5-47c5-b190-72afef560fbe\Banners\
```

The provider categories are:

- `ByPlatformSpecId`
- `ByPlatformName`
- `ByPluginId`
- `BySourceName`
- `Default.png`

The cache key includes the game's platform, plugin, and source identity.
When a value is available from multiple providers, the merged provider
order gives the user override precedence for normal banner categories.
The default banner follows the provider behavior implemented in
`BannerCache`; do not assume it has the same precedence without checking
that code.

Banner controls observe game context changes and invalidate or refresh
their lookup when platform, plugin, source, or game identity changes.

## Theme persistence and backups

When backup and restore is enabled in ThemeExtras settings, `ExtendedTheme`
uses `PersistentPaths` to preserve theme files across theme updates.
Backups are stored in the plugin's Playnite extension data. The plugin
restores files when a theme is loaded and backs up relevant files during
shutdown or theme transitions.

Themes should load images under `PersistentPaths` with WPF
`BitmapCacheOption.OnLoad`. Keeping a file stream open can prevent the
backup/restore process from replacing that image during a theme update.

## Settings and commands

The settings model currently exposes:

- game-menu rating toggle,
- selection preservation while switching views,
- theme backup and restore,
- applying theme icons to Playnite shortcuts,
- commands and converter resources for XAML themes.

The settings view also exposes actions for opening user link-icon and banner
override directories and for inspecting theme backup folders.

## Optional integrations

`ExtrasSettings` discovers optional plugins through Playnite's plugin
collection. It builds menu entries from the plugin's own
`GetGameMenuItems` result instead of introducing compile-time references.
This keeps integrations optional and allows the third-party extension to
own its commands and settings. The shared `CreateGameMenuItems` helper accepts
an optional filter so an integration can expose only part of a plugin's menu
(used for the Metadata Utilities Image Utilities submenu).

The current integration map is maintained in
[integrations.md](integrations.md).

## Screenshot handling

ThemeExtras delegates screenshot-folder opening to the configured
ScreenshotsVisualizer menu action. The obsolete duplicate screenshot path
resolver was removed after it became unused. ThemeExtras does not own the
current list of screenshot sources; ScreenshotsVisualizer does.

## ImageRotater folder integration

ThemeExtras provides direct folder commands for ImageRotater's per-game
artwork. The integration uses ImageRotater's plugin ID and resolves folders
under the Playnite configuration path:

```text
%AppData%\Playnite\ExtensionsData\
  72b7d457-0621-429b-8368-665bc53ff896\Images\<GameId>\
    backgrounds\
    covers\
    logos\
```

The Details View context menu exposes these commands under **Open ImageRotater
Folders**. The parent command is enabled when at least one supported artwork
file exists in `backgrounds`, `covers`, or `logos`; each child command checks
its own directory independently. Supported files are `.jpg`, `.jpeg`, `.png`,
`.bmp`, `.webp`, `.gif`, `.mp4`, and `.webm`. The check only examines files
directly in the artwork directory, so ImageRotater metadata and cache
subdirectories do not make an empty artwork folder appear available.

## Build constraints

The project uses the existing non-SDK solution in `source/Extras.sln`.
Build requirements, NuGet dependencies, the post-build pack step, and
local testing are documented in [development.md](development.md). Do not
use SDK-style migration as a shortcut.
