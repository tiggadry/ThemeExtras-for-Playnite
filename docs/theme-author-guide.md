# Theme author guide

ThemeExtras reads a theme-specific `themeExtras.yaml` file placed next to
the theme's regular `theme.yaml` manifest. ThemeExtras paths in this file
are relative to the theme directory.

## Configure banners and persistent files

A minimal example:

```yaml
ThemeId: MyTheme_01234567-89ab-cdef-0123-456789abcdef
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

Only include the settings your theme uses. `ThemeId` is currently parsed
but has no active runtime consumer in this fork, so do not rely on it to
enable or disable ThemeExtras behavior.

## Banner files

For each configured banner category, place image files in its directory
using the matching platform specification ID, platform name, library
plugin ID, or source name as the file name. For example:

```text
Images/Banners/
├── PlatformSpecId/<platform-specification-id>.png
├── PlatformName/<platform-name>.jpg
├── PluginId/<library-plugin-id>.png
├── SourceName/<source-name>.png
└── UnknownLibrary.png
```

PNG and JPG files are supported in all banner categories. ICO is also
supported for platform-name, plugin-ID, and source-name banners, but not
for platform-specification banners. The default banner is the fallback
when no category-specific banner is found.

The user can supply banners independently of your theme. ThemeExtras reads
those overrides from its `ExtensionsData` directory under Playnite's
`ConfigurationPath`. The common `%AppData%\Playnite` location applies only
to a standard non-portable installation. See
[architecture.md](architecture.md) for provider precedence and exact
folder names.

## Preserve theme files across updates

Add relative files or directories to `PersistentPaths` when ThemeExtras
should back them up and restore them across theme updates. The user must
also enable **Backup and Restore** in ThemeExtras settings.

For example:

```yaml
PersistentPaths:
  - Images/AgeRatings
  - Images/Banners
  - Images/Icons
```

Load images from persistent paths using WPF's `BitmapCacheOption.OnLoad`.
Otherwise WPF may keep a file handle open and prevent ThemeExtras from
replacing the file during restoration.

`PersistentResources` is present in the manifest model but is not
implemented in the current fork. Do not rely on it to preserve XAML
resources.

## Custom controls and converters

ThemeExtras registers its custom controls and converters with Playnite.
The current registered control names, suffix variants, and converter
families are listed in [architecture.md](architecture.md). A control class
existing in the source does not necessarily mean it is registered: for
example, `MediaElementControls` is not currently in the custom-element
registration list.

When adding an optional extension's menu to a theme, use that extension's
Playnite Addon ID for `{PluginStatus ...}` checks. Do not substitute the
runtime `Plugin.Id` GUIDs listed in [integrations.md](integrations.md);
these identifiers serve different purposes. Guard optional plugin
settings with an appropriate fallback so the theme remains usable when
the extension is not installed.

## Further reference

- [Architecture and manifest fields](architecture.md)
- [Optional integrations and identifier types](integrations.md)
- [Troubleshooting](troubleshooting.md)
