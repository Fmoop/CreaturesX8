# CreaturesX8 by FMooP — v2.0.2081 (Unified SDK release)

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
- Internal DSP/content build: 2.0.0.2080; public unified packaging revision: 2.0.2081. Plugin UID: MwF4.
- Author-reported B2080 hardware test on Akai Force, firmware 3.11.0, confirmed on 2026-12-16: all functions working. Test duration not recorded.
- Author-confirmed successful B2080 hardware test on MPC One (Gen2), firmware 3.11.0, reported on 2026-12-16. Test duration not recorded.
- The single SDK ZIP contains ARM32, ARM64 and Windows x64 builds, all byte-identical to B2080. The complete unified v2.0.2081 package was confirmed working by the developer on 2026-12-21 on Akai Force (firmware 3.11.0), MPC One (Gen2, firmware 3.11.0), and MPC 3 Desktop on Windows x64, including the corrected desktop interface. The exact Windows host version and test durations were not recorded. The standalone hardware reports are in tested.json.
- Catalog installation requires MPC OS 3.10.1 or later and External Plugin Support enabled. This is the catalog minimum, not a claim that every OS/device combination has been tested.
- Windows x64: install manually using the same SDK ZIP in MPC 3 Desktop. macOS is not included. OpenMPC Plugin Manager targets standalone hardware, not the Windows host.
- [Unified SDK release v2.0.2081](https://github.com/Fmoop/CreaturesX8/releases/tag/v2.0.2081) is the latest release. [Download the single SDK ZIP](https://github.com/Fmoop/CreaturesX8/releases/download/v2.0.2081/CreaturesX8-2.0.2081-mpc-sdk.zip). The original [v2.0.2080](https://github.com/Fmoop/CreaturesX8/releases/tag/v2.0.2080) remains available. [Catalog PR #1696](https://github.com/open-mpc/mpc-vst-plugins/pull/1696) was merged; v2.0.2081 awaits the automated catalog refresh.

## Installation and safety
Install via a compatible OpenMPC Plugin Manager if the release is available there. For manual installation, extract the SDK plugin folder into VST2 Plugins at the root of your chosen drive. Back up projects and presets, close the host and replace the old folder rather than installing two copies with UID MwF4. Restart and rescan. Start at low monitoring level and use independent output limiting: internal peak protection does not guarantee a ceiling of 0 dBFS. Universal feedback decay has not been established.

Independent community software; not affiliated with or endorsed by Akai Professional or inMusic.

## Support
Report problems via GitHub Issues with device, firmware, plugin version and reproduction steps.

## License
Free to download and use; closed source. FMooP authorizes OpenMPC to host the converted installation packages and confirms redistribution rights for all bundled assets. See [LICENSE](LICENSE).

For bug reports, feature requests and troubleshooting, see [FMooP support guidelines](SUPPORT.md) and [GitHub Issues](https://github.com/Fmoop/CreaturesX8/issues).
