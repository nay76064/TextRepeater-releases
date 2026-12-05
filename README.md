# Text Repeater

A Burmese/English text-repetition utility for Android — repeat, transform, decorate and
share text. Fully offline and on-device: no accounts, no analytics.

**⬇ Download the signed APK from the [latest release](https://github.com/nay76064/TextRepeater-releases/releases/latest)**

## Features

- **Repeat** any message with a chosen quantity and separator (new line, space, comma,
  period, or custom) — or insert random text
- **Progressive patterns** — linear (+), triangle and wave growth, plus line numbers,
  decoration and a kaomoji/emoticon set
- **Transform** — uppercase / lowercase, undo, copy to clipboard, file download and the
  Android share sheet
- **Preset library** — save presets and keep history, browsable by Burmese / English /
  Growth / Fun with instant search
- **Burmese + English UI** with light and dark themes — designed for Myanmar

## Install

1. Download `TextRepeater-<version>.apk` from the
   [Releases page](https://github.com/nay76064/TextRepeater-releases/releases).
2. Open the file on your Android device and allow installation from that source when
   prompted (sideload).
3. Requires **Android 7.0 (API 24)** or newer.

Every build since 1.0.0 is signed with the same certificate, so updates install in
place — no uninstall, no data loss.

### Verify your download

- **Signing certificate** — every release APK must present this SHA-256 digest:

  `79fad0a1199bb3ae0ec5d6911592afb61a01f2b36b97dbc181ae8ea7277c9ca3`

  ```bash
  apksigner verify --print-certs TextRepeater-<version>.apk   # compare the SHA-256 digest
  ```

- **File checksum** — each release's notes list the exact SHA-256 of the attached
  APK; compare it with:

  ```bash
  sha256sum TextRepeater-<version>.apk
  ```

## App info

| | |
|---|---|
| Android package | `com.textrepeater.burmese` |
| Current version | see the [Releases page](https://github.com/nay76064/TextRepeater-releases/releases/latest) |
| Platform | Android 7.0+ (API 24); `versionCode` increments on every release |
| Source code | Not published — this repository distributes binaries only |
| License | Proprietary — see [LICENSE](LICENSE) |
| Changelog | [CHANGELOG.md](CHANGELOG.md) |

## Cutting a release (maintainers)

Releases are built from the private source repository; this repository only publishes
them.

1. **Source repo** — increment `versionCode` and set `versionName` in
   `www/android/app/build.gradle`, mirror `versionName` in `www/package.json`, build
   with `www/apk-build.sh`, verify the signer fingerprint, commit on `main`. Record the
   APK's checksum:
   `sha256sum www/android/app/build/outputs/apk/release/app-release.apk`.
2. **This repo** — add a `## [X.Y.Z] - YYYY-MM-DD` section to
   [CHANGELOG.md](CHANGELOG.md), including the APK's SHA-256 under `### Notes` so it is
   published with the release notes, and commit it. The section must exist in the commit
   the tag will point at.
3. **Tag here** — the [release workflow](.github/workflows/release.yml) creates the
   GitHub Release with notes parsed from that CHANGELOG section. Watch it finish —
   `gh release upload` fails if the Release does not exist yet:

   ```bash
   git tag -a vX.Y.Z -m "Text Repeater vX.Y.Z"
   git push origin main vX.Y.Z
   gh run watch --exit-status --repo nay76064/TextRepeater-releases \
     "$(gh run list --repo nay76064/TextRepeater-releases --limit 1 --json databaseId -q '.[0].databaseId')"
   ```

   If the workflow fails, add the missing CHANGELOG section on `main` and commit.
   No release was published, so the tag can be redone: the *Release tags are
   immutable* ruleset (Settings → Rules) blocks tag deletion — temporarily disable
   it, delete the failed tag, re-create it on the corrected commit, push, and
   re-enable the ruleset.
4. **Attach the APK** built in step 1 — run this from the source-repo clone:

   ```bash
   gh release upload vX.Y.Z www/android/app/build/outputs/apk/release/app-release.apk \
     --repo nay76064/TextRepeater-releases
   ```

   The release notes come from CHANGELOG.md and are refreshed by the workflow on every
   run — never edit published notes by hand, they would be overwritten.
5. **Record the shipped commit** — back in the source repo:

   ```bash
   git tag -a vX.Y.Z -m "Text Repeater vX.Y.Z"
   git push origin vX.Y.Z
   ```

Keystores, signing passwords and other credentials never leave the maintainer's
machine and are never committed here (see [.gitignore](.gitignore)); APKs are attached
to GitHub Releases, never committed to git.

## Security

Report a vulnerability privately — see [SECURITY.md](SECURITY.md).

## License

Proprietary software, © 2025–2026 Nay Win Aung. Free to download and use personally;
the source code is not published, and redistribution or modification is not permitted.
See [LICENSE](LICENSE) for the full terms. Contact: nay76064@gmail.com
