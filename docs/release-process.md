# Release process

## Current repository status

The checked-in metadata still describes the upstream ThemeExtras 1.4.4
package. `source\extension.yaml` retains the upstream Addon ID and version,
`AddonManifest\felixkmh_Extras_Plugin.yaml` points to the upstream
repository, and the entries in
`InstallerManifest\felixkmh_Extras_Plugin.yaml` link to upstream release
packages. No GitHub Actions workflow was found under
`.github\workflows`.

This fork also retains the upstream Addon ID and runtime plugin ID. Do not
publish a fork package as an update to the shared catalog identity without
first deciding how it should be distributed. A separate catalog identity
would require an explicit compatibility plan for plugin IDs, theme
bindings, user data folders, and existing installations.

## Before preparing a release

1. Agree on the distribution model: private/local package, a fork-specific
   catalog identity, or a coordinated upstream release.
2. Decide the release version and minimum Playnite API/runtime
   compatibility based on a real build and test installation. Do not
   infer the runtime minimum from the PlayniteSDK NuGet version.
3. Update `CHANGELOG.md` with user-visible changes and compatibility
   notes.
4. Review the plugin identity, version, package filename, and installer
   manifest URLs as a single change. Do not leave upstream package URLs
   paired with fork release metadata.
5. Build and package using the instructions in
   [development.md](development.md).
6. Install the package in an isolated Playnite profile and verify startup,
   settings, the changed feature, and behavior when optional integrations
   are absent.

## Version and package metadata

`source\extension.yaml` currently identifies the extension as version
`1.4.4`. The assembly version in
`source\Properties\AssemblyInfo.cs` is independently set to `1.0.0.0`;
do not treat it as the Playnite package version. The installer manifest is
the release index for package URLs and `RequiredApiVersion`, so keep its
entries consistent with the actual built package and tested compatibility.

The existing manifests are upstream-facing metadata, not a ready-made
release configuration for this fork. Until a distribution decision is
made, avoid changing these IDs or URLs as part of routine documentation
or source changes.

## Publishing checklist

- [ ] Release notes describe the user-facing changes and known limitations.
- [ ] The chosen Addon ID and runtime plugin ID are intentional and
  compatible with the distribution plan.
- [ ] Package version, filename, release tag, and manifest URL agree.
- [ ] Required Playnite API version is tested, not guessed from the SDK.
- [ ] The generated `.pext` package installs and runs in an isolated
  profile.
- [ ] Optional extension integrations remain optional.
- [ ] The GitHub release and installer manifest point to the intended
  package, not the upstream package.
- [ ] No machine-specific paths, local test data, or secrets are included.
