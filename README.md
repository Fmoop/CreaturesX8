# CreaturesX8 by FMooP — v2.0.2080 (B2080)

**Eight Creatures. Infinite Sound.**

CreaturesX8 is a stereo multi-effects insert with eight independently switchable engines, 64 algorithms, reorderable routing and hands-on Q-Link and touchscreen control.

| Engine | Function |
|---|---|
| DYN | Dynamics and transient shaping |
| EQ | Tone shaping and equalization |
| PITCH | Pitch shifting and harmonies |
| DIRT | Lo-fi, tape and granular textures |
| GRIT | Drive and distortion |
| MOD | Modulation |
| TIME | Delay |
| SPACE | Reverb |

Use PEDAL to activate engines, ROUTE to reorder the chain, engine pages to select models and edit parameters, and GLOBAL for board-wide controls and optional limiting. The native INIT BOARD preset provides a starting point.

## Compatibility and status
- Internal build: 2.0.0.2080; public release version: 2.0.2080. Plugin UID: MwF4.
- Author-reported B2080 hardware test on Akai Force, firmware 3.11.0, confirmed on 2026-12-16: all functions working. Test duration not recorded.
- Author-confirmed successful B2080 hardware test on MPC One (Gen2), firmware 3.11.0, reported on 2026-12-16. Test duration not recorded.
- ARM32 and ARM64 builds are supplied in the SDK package.
- Catalog installation requires MPC OS 3.10.1 or later and External Plugin Support enabled. This is the catalog minimum, not a claim that every OS/device combination has been tested.
- Windows is not included in this MPC SDK asset. No separate Windows download is currently published for this release.
- [Public SDK release v2.0.2080](https://github.com/Fmoop/CreaturesX8/releases/tag/v2.0.2080) is available; the corrected SDK package uses the public version 2.0.2080. The official Catalog build passed on 2026-12-17; [Catalog PR #1696](https://github.com/open-mpc/mpc-vst-plugins/pull/1696) has been merged.

## Installation and safety
Install via a compatible OpenMPC Plugin Manager if the release is available there. For manual installation, extract the SDK plugin folder into VST2 Plugins at the root of your chosen drive. Back up projects and presets, close the host and replace the old folder rather than installing two copies with UID MwF4. Restart and rescan. Start at low monitoring level and use independent output limiting: internal peak protection does not guarantee a ceiling of 0 dBFS. Universal feedback decay has not been established.

Independent community software; not affiliated with or endorsed by Akai Professional or inMusic.

## Support
Report problems via GitHub Issues with device, firmware, plugin version and reproduction steps.

## License
Free to download and use; closed source. FMooP authorizes OpenMPC to host the converted installation packages and confirms redistribution rights for all bundled assets. See [LICENSE](LICENSE).

For bug reports, feature requests and troubleshooting, see [FMooP support guidelines](SUPPORT.md) and [GitHub Issues](https://github.com/Fmoop/CreaturesX8/issues).
