# Changelog

All notable changes to this project will be documented in this file.
The format is based on **Keep a Changelog**, and this project follows a custom versioning scheme:

**MAJOR.FOUNDRY.PATCH**

- **MAJOR** → Breaking structural changes
- **FOUNDRY** → Foundry VTT major compatibility version
- **PATCH** → Improvements, fixes, and incremental updates

---

## [Unreleased]

## [1.14.8] - 2026-12-11

### Changed

- Record verified compatibility with Foundry VTT 14.371 and D&D 5e 6.1.2. QA exercised the runtime from the v1.14.7 ZIP, which passed the death-save indicator and healing checks for linked and unlinked tokens. [QA report](https://github.com/foundryvtt-sinregistrar/dnd5e-compatibility-checker/blob/main/reports/qa-foundry-14.371-dnd5e-6.1.2-2026-12-09.md#ciclo-con-los-siete-zip-publicados)

### Fixed

- Synchronize the module version and compatibility tables in both READMEs and use the latest release banner.

## [1.14.7] - 2026-11-27

### Fixed

- Render the complete D&D5e version in release banners so minor and major upgrades do not block publication.
- Add presentation regression tests for D&D5e 6.1.1, longer versions, and the current manifest.

The v1.14.6 tag is retained for traceability; its release workflow stopped before creating a release.

## [1.14.6] - 2026-11-27

### Changed

- Verified compatibility with Foundry VTT 14.370 and D&D5e 6.1.1.

### Fixed

- Exclude development-only files from release packages.

## [1.14.5] - 2026-10-27

### Changed
- Verified compatibility with Foundry VTT 14.369 and D&D5e 6.0.6.

### Fixed
- Validated the death overlay on a token at 0 HP with three failed death saves.

## [1.14.4] - 2026-10-22

### Added
- —

### Changed
- —

### Fixed
- Restored the required alignment between the release tag and the manifest version after the unsuccessful `v1.14.3` release attempt.

---

## [1.14.2] - 2026-10-22

### Added
- Continuous validation workflow for pushes and pull requests.
- Manifest, status-effect, and release-package tests.
- SHA-256 checksums and a release-local `module.json` for distributable assets.

### Changed
- Standardized release packaging and GitHub Actions around the tagged commit.
- Normalized repository text-file settings and excluded internal application notes from release archives.

---

## [1.14.1] - 2026-10-22

### Changed
- Declared compatibility with Foundry VTT `14.367` minimum and `14.368` verified.
- Declared D&D5e `6.0.3` as the minimum and verified system version.

### Fixed
- Read `CONFIG.statusEffects` correctly when D&D5e 6.0.x provides it as an object keyed by status ID.

---

## [1.14.0] - 2026-06-18

### Added
- First public release targeting **Foundry VTT v14**.
- Death-save based visual overlay for D&D5e tokens at 0 HP.
- Progressive opacity by failed death saving throws: 1, 2 and 3+ failures.
- Optional faint overlay at 0 HP and 0 death failures.
- Red token border while the death overlay is active.
- Automatic **Dead / Muerto** status application at 3+ death failures.
- Optional removal of **Bloodied / Ensangrentado** when Dead is applied.
- World settings for icon path, color, opacity, status handling and healing behavior.
- Module i18n support via `lang/en.json` and `lang/es.json`.
- Bilingual documentation: `README.md` and `README.en.md`.
- Developer documentation in `DEVELOPER.md`.
- Release packaging script: `dev-tools/buildScripts/build_release.py`.
- GitHub Actions release workflow generating draft releases from `v*` tags.

### Changed
- Public module id standardized as `dnd5e-death-token-effects`.
- `module.json` manifest/download URLs target GitHub release assets.
- Settings labels now use localization keys.
- Release ZIP contents are controlled through `.gitattributes` and `export-ignore`.

### Fixed
- Legacy settings are still registered as hidden settings to avoid upgrade warnings from older local versions.
- Legacy token image replacement flags are restored and cleaned up safely.
- Duplicate ActiveEffect creation is guarded when applying Dead.
- Overlay and border are non-interactive so they do not block token interaction.

---

## Version Links

[Unreleased]: https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/compare/v1.14.8...HEAD
[1.14.8]: https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases/tag/v1.14.8
[1.14.7]: https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases/tag/v1.14.7
[1.14.2]: https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases/tag/v1.14.2
[1.14.1]: https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases/tag/v1.14.1
[1.14.0]: https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases/tag/v1.14.0
[1.14.6]: https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases/tag/v1.14.6
