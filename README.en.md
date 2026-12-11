# D&D5e Death Token Effects

[Español](README.md) | **English**

<p align="center">
  <img src="docs/foundry/assets/banner-death-token-effects-en.webp" alt="D&amp;D5e Death Token Effects">
</p>

[![Latest release](https://img.shields.io/github/v/release/foundryvtt-sinregistrar/dnd5e-death-token-effects?label=release)](https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases/latest)
[![Total downloads](https://img.shields.io/github/downloads/foundryvtt-sinregistrar/dnd5e-death-token-effects/total?label=total%20downloads)](https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases)

A Foundry VTT module for dnd5e. It displays an icon and border on the token based on failed death saving throws. It can automatically apply **Dead** and remove **Bloodied**.

## Compatibility

Minimum and verified versions declared for module release **1.14.8**.

| Component | Minimum version | Verified version |
| --- | --- | --- |
| Foundry VTT | 14.367 | 14.371 |
| dnd5e | 6.0.3 | 6.1.2 |

Testing on Foundry VTT **14.371** and dnd5e **6.1.2** used the **1.14.7** ZIP. It verified that the indicator appears and is removed on healing for linked and unlinked tokens. [QA report](https://github.com/foundryvtt-sinregistrar/dnd5e-compatibility-checker/blob/main/reports/qa-foundry-14.371-dnd5e-6.1.2-2026-12-09.md#ciclo-con-los-siete-zip-publicados)

## Installation

1. In Foundry’s Add-on Modules browser, select **Install Module**.
2. Paste this URL into the manifest field and install the module.

   ```text
   https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases/latest/download/module.json
   ```

For manual installation, download the ZIP from the [latest release](https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/releases/latest) and extract it to `Data/modules/dnd5e-death-token-effects/` in Foundry’s data directory. Check that `module.json` is directly in that folder and restart Foundry.

## Activation and use

1. Open a dnd5e world and enable **D&D5e Death Token Effects** in **Manage Modules**.
2. Use a token in the scene. The module updates the indicator when hit points (HP) or the number of failed death saving throws change.

| HP and failed death saving throws | Module indicator | Actor statuses |
| --- | --- | --- |
| Above 0 HP | Hidden | Removes **Dead** if that setting is enabled |
| 0 HP or below, 0 failures | Icon at 12% opacity and border (hidden by default) | No status changes |
| 0 HP or below, 1 failure | Icon at 25% opacity and border | No status changes |
| 0 HP or below, 2 failures | Icon at 50% opacity and border | No status changes |
| 0 HP or below, 3 or more failures | Icon at 80% opacity and border | Applies **Dead** and removes **Bloodied**, depending on their respective settings |

The table shows the default icon opacities. Healing above 0 HP removes the icon and border. Automatic removal of **Dead** is disabled by default. Automatic status changes run from the GM client.

The icon appears in the lower-right corner with a 3 px inset and stays upright when the token rotates. The icon and border sit over the original image, and the token still responds to double-clicks.

## Settings

As GM, open **Configure Settings → Module Settings → D&D5e Death Token Effects**.

| Setting | Default value |
| --- | --- |
| **Overlay image** | `systems/dnd5e/icons/svg/statuses/dead.svg` |
| **Overlay image color** | `#8B0000` |
| **Opacity with 1 death failure** | `0.25` |
| **Opacity with 2 death failures** | `0.50` |
| **Opacity with 3+ death failures** | `0.80` |
| **Show icon with 0 failures** | Disabled |
| **Opacity with 0 failures** | `0.12` |
| **Fit overlay image to token grid size** | Enabled |
| **Icon size relative to token** | `0.50` |
| **Apply Dead status at 3+ failures** | Enabled |
| **Remove Bloodied status on death** | Enabled |
| **Apply Dead as status overlay** | Disabled |
| **Remove Dead when healed** | Disabled |

The overlay image color applies to both the icon and the border. The zero-failure opacity is used when **Show icon with 0 failures** is enabled. **Apply Dead as status overlay** adds Foundry’s status overlay when applying **Dead**. The module’s own indicator follows the HP and failure table.

## Screenshots

Sequence from full HP through the third failed death saving throw.

| State | Screenshot |
| --- | --- |
| Full HP | ![Healthy token](docs/images/status-demo/01-full-hp.png) |
| Half HP | ![Wounded token](docs/images/status-demo/02-half-hp.png) |
| 1 HP | ![Token at 1 HP](docs/images/status-demo/03-one-hp.png) |
| 0 HP and no failures | ![Dying token at 0 HP](docs/images/status-demo/04-zero-hp-dying.png) |
| 1 failed death saving throw | ![Token with 1 death saving throw failure](docs/images/status-demo/05-death-save-failure-1.png) |
| 2 failed death saving throws | ![Token with 2 death saving throw failures](docs/images/status-demo/06-death-save-failure-2.png) |
| 3 failures with the Dead status | ![Dead token with 3 death saving throw failures](docs/images/status-demo/07-death-save-failure-3-dead.png) |

## Updating

Update the module from Foundry’s Add-on Modules browser. See the [changelog](CHANGELOG.md) for fixes and verified versions.

## Limitations

The indicator depends on the HP and failures recorded by dnd5e. The game system handles death saving throws and their resolution.

## Support

Report problems in the [module issue tracker](https://github.com/foundryvtt-sinregistrar/dnd5e-death-token-effects/issues). Include the Foundry VTT, dnd5e, and module versions, and specify whether the token is linked.

## Development

- [Technical documentation and release workflow](DEVELOPER.md).
- [Versioning scheme](CHANGELOG.md).
- [Generating the Foundry banner](docs/foundry/README.md).

## License and credits

Module maintained by `foundryvtt-sinregistrar`. [MIT license](LICENSE)
