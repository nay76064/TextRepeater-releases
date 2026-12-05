# Changelog

All notable changes to **Text Repeater** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Every
release corresponds to a `vX.Y.Z` tag in this repository, and the release workflow
turns the matching section below into that release's notes — so each tagged version
must have a `## [X.Y.Z] - YYYY-MM-DD` section here before the tag is pushed.

## [Unreleased]

## [1.1.0] - 2026-11-30

### Added

- New app mark — a bold "T" trailed by two fading duplicates (*text, repeated*); every
  web/Android icon and splash is regenerated from a single source of truth
  (`icon/generate_icon.py`)
- Maskable PWA icon (`purpose: maskable`) and `apple-touch-icon`; favicon and splash
  loader use the new mark inline
- `AGENTS.md` agent rules and a gitleaks pre-commit hook

### Changed

- Adaptive launcher icons cleaned up: dropped the 16.7% insets (foreground already
  sized to the safe zone)
- Release signing migrated to `TEXTREPEATER_*` properties in user-level
  `~/.gradle/gradle.properties`, with fail-fast validation — a build can no longer
  silently come out unsigned

### Fixed

- Signing failures caused by single-quoted password values in the properties file
  (the quotes became part of the value)

### Notes

- `versionCode` **3**, signed with the same certificate as 1.0.0, so it installs as a
  normal in-place update.
- `TextRepeater-1.1.0.apk` SHA-256:
  `c87c0d310740f17af3b2214d6c7f95dbfdae828ede610d88da066431d06b7bce`

## [1.0.0] - 2026-11-30

### Added

- First published build of Text Repeater: repeat, transform, decorate and share text,
  offline and on-device, with a Burmese/English UI

### Notes

- `versionCode` **2**; built 2026-11-29 from the release-ready tree
- Includes the Phase 1–4 security/code remediation and release packaging
- `TextRepeater-1.0.0.apk` SHA-256:
  `dba4e7c51b321c9faac90e4c8f0cb1cd136ae643dc43f0d25518b2566dd25070`
