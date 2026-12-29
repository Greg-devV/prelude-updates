# Preparing a Prelude Rehearsal release

Use **GitHub Releases** for downloads. Keep application source, signing keys, credentials and library data out of this repository.

## Prepare and stage

1. In the app workspace, choose a version higher than the installed version, such as `0.2.1` after `0.2.0`. Use the same version in the app, archive names and release tag (`v0.2.1`).
2. Build each supported platform with the channel's public key and [manifest address](https://github.com/Greg-devV/prelude-updates/releases/latest/download/latest.json). Finish platform signing and notarization before making the final archives.
3. Generate one signed `latest.json` with the [NSH release tool](https://nsh.dev/docs/app-updates/). Use the tag-specific asset prefix `https://github.com/Greg-devV/prelude-updates/releases/download/v<VERSION>` with `--base-url`. The app uses that address to fetch the exact build it checked.
4. Create a **draft** release. Attach `latest.json`, `latest.json.sig`, the referenced archives for all supported platforms and any localized notes. Include installation instructions and describe changes for operators.
5. Verify the signed manifest and the exact downloaded archives. Test an upgrade from the previous installation, an off-air restart, and recovery with a disposable copy of a library. Check that the library, layouts and media references survive the upgrade.

## Distribution

A private repository can stage releases for reviewers with access. Prelude checks for updates without GitHub credentials. For public distribution, the manifest, its signature and every referenced file must be accessible without signing in.

After approval, publish a stable release and mark it as latest. Drafts and prereleases do not reach the default feed. Check the manifest and downloads from a signed-out session, then check for updates from an older installed build. Keep previous archives available. Ship fixes under a higher version.
