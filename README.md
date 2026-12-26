# ThemeExtras

ThemeExtras is a Playnite Desktop extension that adds theme-oriented
controls, banner providers, theme persistence, converters, and optional
integrations with other Playnite extensions.

This repository is a maintained fork of
[felixkmh/ThemeExtras-for-Playnite](https://github.com/felixkmh/ThemeExtras-for-Playnite).
The fork preserves the original extension identity so existing themes can
continue to use the ThemeExtras manifest format.

## Features

- Theme-provided banners with user override folders.
- Banner lookup by platform specification, platform name, plugin ID, and
  game source.
- Theme backup and restore for paths declared by a theme.
- Custom theme controls such as banners, ratings, links, completion
  status, editable tags, and banner data.
- Additional value converters and commands exposed to XAML themes,
  including URL icon, power, inverse, multiply, and divide converters.
- Optional game-menu integrations for selected Playnite extensions,
  including the Metadata Utilities Image Utilities menu (flip and rotate
  backgrounds, covers, icons, and logos).
- ImageRotater folder actions for opening the selected game's covers,
  backgrounds, and logos directories.
- Theme and plugin folder actions from the Playnite game menu.

## Requirements and compatibility

- The upstream 1.4.4 package declares Playnite API 6.4.0 and Playnite 10
  as its compatibility baseline.
- This fork's source currently references PlayniteSDK 6.18.0. That build
  dependency does not, by itself, establish the minimum Playnite version
  supported at runtime.
- .NET Framework 4.6.2.
- A theme that uses the ThemeExtras manifest format for theme-specific
  banners or persistent files.

The project is a legacy .NET Framework project and is not SDK-style. See
[development.md](docs/development.md) for build requirements and the
compatibility caveats.

## Installation

The add-on manifest in this fork retains the upstream Addon ID and points
to the upstream installer manifest. Installing ThemeExtras from Playnite's
add-on browser therefore installs the upstream package, not the fork's
newer source changes.

To use fork-specific changes, build and package this repository by following
[development.md](docs/development.md). The fork and upstream share an Addon
ID, so they cannot be installed side by side as separate add-ons; installing
or updating one may replace the other. See
[release-process.md](docs/release-process.md) before publishing a fork
package.

Optional integrations are detected at runtime. ThemeExtras does not require
those extensions to be installed.

## Theme configuration

A theme can provide `themeExtras.yaml` next to its regular theme manifest.
The file may contain:

```yaml
ThemeId: your-theme-id
PersistentPaths:
  - Images/Banners
BannersBySpecIdPath: Images/Banners/PlatformSpecId
BannersByPlatformNamePath: Images/Banners/PlatformName
BannersByPluginIdPath: Images/Banners/PluginId
BannersBySourceNamePath: Images/Banners/SourceName
DefaultBannerPath: Images/Banners/UnknownLibrary.png
BannerDecodeHeight: 75
WebsiteIconsPath: Images/LinkIcons
```

All paths are relative to the theme directory. See
[architecture.md](docs/architecture.md) for the complete manifest model and
backup behavior.

Banner filenames use the platform specification ID, platform name, plugin
ID, or source name, depending on the configured folder. PNG and JPG are
supported across banner categories; ICO files are also supported for
platform-name, plugin-ID, and source-name banners. Website icons use the
relevant domain or subdomain name. See the
[theme-author guide](docs/theme-author-guide.md) for examples.

## User banner overrides

ThemeExtras creates user override folders below Playnite's configuration
directory. The example below assumes the default non-portable Playnite
location; portable and custom installations use their configured
`ConfigurationPath` instead:

```text
%AppData%\Playnite\ExtensionsData\d2039edd-78f5-47c5-b190-72afef560fbe\Banners\
├── Default.png
├── ByPlatformSpecId\
├── ByPlatformName\
├── ByPluginId\
└── BySourceName\
```

User overrides are loaded in addition to theme-provided banners. The
lookup order is documented in [architecture.md](docs/architecture.md).

Images stored under `PersistentPaths` should be loaded by a theme with WPF
`CacheOption=OnLoad`; otherwise an open image stream can prevent ThemeExtras
from replacing the file during theme restoration.

## Optional integrations

ThemeExtras can expose commands from optional extensions in the selected
game menu. Current integrations and their behavior are listed in
[integrations.md](docs/integrations.md).

The ImageRotater integration exposes the extension's game-menu commands
and settings. It also adds an **Open ImageRotater Folders** submenu to the
selected game's Details View context menu, with separate actions for
`backgrounds`, `covers`, and `logos`. The parent item is disabled when
none of those directories contains supported artwork.

## Documentation

- [Theme author guide](docs/theme-author-guide.md)
- [Architecture](docs/architecture.md)
- [Optional integrations](docs/integrations.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Development](docs/development.md)
- [Release process](docs/release-process.md)
- [Changelog](CHANGELOG.md)

## Troubleshooting

If a menu entry or banner is missing, start with
[troubleshooting.md](docs/troubleshooting.md).

## Development

See [development.md](docs/development.md) for build, package, and local
testing instructions. The repository uses a legacy project format; do not
migrate it to SDK-style or introduce newer .NET requirements without a
deliberate compatibility decision.

## License and upstream

See [LICENSE.txt](LICENSE.txt) for licensing information. The upstream
project and its original documentation are available at
[felixkmh/ThemeExtras-for-Playnite](https://github.com/felixkmh/ThemeExtras-for-Playnite).
