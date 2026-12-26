# Optional integrations

ThemeExtras discovers optional extensions at runtime. They are not
compile-time dependencies and should not be required for ThemeExtras to
load.

## Identifier types

The GUIDs in the table are the runtime `Plugin.Id` values checked by
ThemeExtras. They are not necessarily the Playnite Addon IDs used by the
theme's `{PluginStatus ...}` markup. An extension's add-on ID, runtime GUID,
and `ExtensionsData` directory can be different identifiers. Use the
extension manifest for `{PluginStatus ...}` and the runtime GUID shown here
only for code-level integration diagnostics.

The paths below are relative to Playnite's `ConfigurationPath`. The common
`%AppData%\Playnite` prefix applies only to a standard non-portable
installation.

| Extension | Runtime `Plugin.Id` | Data directory ID used by ThemeExtras | ThemeExtras behavior |
|---|---|---|---|
| Extra Metadata Loader | `705fdbca-e1fc-4004-b839-1d040b8b4429` | — | Exposes the selected game's menu items and a settings entry |
| BackgroundChanger | `3afdd02b-db6c-4b60-8faa-2971d6dfad2a` | `3afdd02b-db6c-4b60-8faa-2971d6dfad2a` | Exposes menu items/settings and opens the game's BackgroundChanger folder when available |
| ImageRotater | `72b7d457-0621-429b-8368-665bc53ff896` | `72b7d457-0621-429b-8368-665bc53ff896` | Exposes menu items/settings and opens the game's `backgrounds`, `covers`, and `logos` folders |
| Metadata Utilities | `485ab5f0-bfb1-4c17-93cc-20d8338673be` | — | Exposes only the Image Utilities submenu and a settings entry |
| ScreenshotsVisualizer | `c6c8276f-91bf-48e5-a1d1-4bee0b493488` | — | Exposes menu items and delegates screenshot-folder opening to the extension |
| ScreenshotUtilities | `485d682f-73e9-4d54-b16f-b8dd49e88f90` | — | Exposes the selected game's commands and a settings entry |
| UniPlaySong | `a1b2c3d4-e5f6-7890-abcd-ef1234567890` | — | Exposes the selected game's menu items and a settings entry; see verification note below |
| SaveFileView | `f68f302b-9799-4b77-a982-4bfca97130e2` | `f68f302b-9799-4b77-a982-4bfca97130e2` | Resolves configured save and configuration folders for the selected game |

### UniPlaySong runtime identifier

The unusual GUID `a1b2c3d4-e5f6-7890-abcd-ef1234567890` is the actual
runtime `Plugin.Id` of UniPlaySong, verified against a running Playnite
instance. If integration actions are unavailable in another installation,
check the installed plugin's runtime identifier and version; the Addon ID
and display name are not substitutes.

## Game-menu delegation

For integrations that expose Playnite game-menu items, ThemeExtras asks
the optional plugin for its items and reconstructs their menu hierarchy
inside the ThemeExtras menu. It invokes the original action when the user
selects an entry. The current helper builds these entries for the first
selected game.

This approach means:

- ThemeExtras does not compile against optional extension assemblies.
- The optional extension remains responsible for its action behavior.
- Changes to a third-party extension's menu identifiers or descriptions
  can require a ThemeExtras compatibility fix.
- The theme should guard optional entries with the extension's
  `{PluginStatus ...}` add-on identifier and provide a fallback value for
  `{PluginSettings ...}` bindings.

Menu delegation can filter third-party items before building the menu.
Metadata Utilities uses this to expose only its Image Utilities section,
not metadata editing, merging, or quick-add actions.

## Metadata Utilities

ThemeExtras exposes `Menus.ImageUtilitiesGameMenuItems` and adds a settings
entry. The filtered menu contains image actions for backgrounds, covers,
icons, and logos when Metadata Utilities provides those actions for the
selected game. The required localized menu section is
`LOCMetadataUtilitiesMenuImageUtilities`.

The integration depends on a Metadata Utilities version that exposes this
menu section and the corresponding game-menu actions. The release date
previously mentioned in this document was a historical observation, not a
minimum-version guarantee.

## ImageRotater

ThemeExtras exposes ImageRotater's selected-game menu items and settings.
It also provides an **Open ImageRotater Folders** submenu for the selected
game. Its folder layout is:

```text
<ConfigurationPath>\ExtensionsData\
  72b7d457-0621-429b-8368-665bc53ff896\Images\<GameId>\
    backgrounds\
    covers\
    logos\
```

The parent action is enabled when any of the three directories contains a
supported image or video. Each child action checks its own directory.
Supported extensions are `.jpg`, `.jpeg`, `.png`, `.bmp`, `.webp`, `.gif`,
`.mp4`, and `.webm`. The check only examines files directly in the artwork
directory, so metadata and cache subdirectories do not count.

## ScreenshotsVisualizer

ThemeExtras locates the ScreenshotsVisualizer menu item for opening
screenshot directories by its localized resource description
`LOCSsvOpenScreenshotsDirectory`, then invokes the extension's action for
the selected game.

Configure screenshot sources in ScreenshotsVisualizer. ThemeExtras does
not maintain a second screenshot-source configuration. If the expected
action is unavailable, the ThemeExtras folder command reports that no
screenshot folder was found.

## SaveFileView

ThemeExtras reads SaveFileView's per-game JSON from its `ExtensionsData`
directory and resolves placeholders such as user profile, AppData, Steam,
Ubisoft, and wildcard user identifiers. It only exposes folders that can
be resolved from the saved data and exist on disk.

This is a compatibility bridge, not a replacement for SaveFileView's
online directory data. If SaveFileView has no saved data for a game,
ThemeExtras cannot invent the missing paths.

## Direct folder actions

ThemeExtras also provides direct actions for Playnite's metadata directory,
Extra Metadata Loader's folder, BackgroundChanger's per-game folder,
ImageRotater's artwork folders, and the selected game's install location.
These commands validate paths before opening them and report failures
through Playnite's UI or log.
