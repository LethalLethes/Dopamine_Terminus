# Dopamine + Terminus

> **⚠️ Experimental Research Build — Not for Daily Use**
>
> This repository is an experimental integration combining [`opa334/Dopamine`](https://github.com/opa334/Dopamine) with [`Revealer-team/Terminus`](https://github.com/Revealer-team/Terminus) for security research and testing on **iOS 27.0 – 27.2.1 (A12 / A13)**.
> It is **not** a finished or officially supported release. End users are strongly advised to wait for an official release from **opa334** and the **Dopamine team**.

---

## Overview

This fork integrates the **Terminus** Apple Neural Engine (ANE) kernel read/write (`krw`) exploit into Dopamine's modular exploit framework alongside the **momentarius** A12/A13 PPL bypass:

| Layer | Component | Target Range | Role |
|---|---|---|---|
| **Kernel Exploit** | `Terminus` (`sources/krw` + `kaslr`) | iOS 27.0 – 27.2.1 | Kernel R/W (`kreadbuf` / `kwritebuf`) & dynamic KASLR slide recovery |
| **PPL Bypass** | `momentarius` | A12 / A13 (extended to 27.2.1) | Page Protection Layer bypass (`pplwrite`) |
| **Jailbreak Platform** | `Dopamine` (`BaseBin`, `ElleKit`, Procursus) | Rootless (`/var/jb`) | `libjailbreak`, `jailbreakd`, `launchdhook`, TrustCache, package management |

---

## Repository Changes

- **`Application/Dopamine/Exploits/terminus/`**
  - `Info.plist`: Registers `terminus` as a `Kernel` exploit (`27.0` – `27.2.1`, priority `1000`).
  - `terminus.h` / `terminus.m`: Wrapper implementing `exploit_init` / `exploit_deinit`, bridging `krw_init`, `krw_deinit`, `krw_kreadbuf`, `krw_kwritebuf`, and `krw_info().kernelSlide` to Dopamine's `gPrimitives` and `gSystemInfo`.
  - Bundled `krw/`, `kaslr/`, `third_party/libgrabkernel2`, `third_party/partial`, and all 12 ANE `.hwx` templates (also staged under `Application/Dopamine/Resources/`).
- **`Application/Dopamine/Exploits/momentarius/Info.plist`**
  - Extended `DPSupportedRanges -> End` from `26.0.1` to `27.2.1` for testing alongside `terminus` on A12/A13 devices.
- **`Application/Dopamine.xcodeproj/project.pbxproj`**
  - Added and embedded `terminus.framework` (`-lcompression`, `-lz`).
- **`.github/workflows/main.yml` & `.sh` scripts**
  - Restored executable permissions (`100755`) on shell scripts (`download_bootstraps.sh`, etc.).

---

## Build Requirements

- **macOS**: **macOS Sonoma 14.5+** or **macOS Sequoia 15.x** *(earlier macOS releases such as Big Sur / Monterey / Ventura are not supported)*.
- **Xcode**: **Xcode 16.0+** (recommended **Xcode 16.2 – 16.4** or `latest-stable`), required by `objectVersion = 70` (`PBXFileSystemSynchronizedRootGroup`) and deployment target `26.1`.
- **Toolchain**: `Theos`, `Procursus` (`ldid`, `trustcache`, `findutils`, `coreutils`, `sed`), `gmake`, and `libarchive`.

### Building via GitHub Actions

Trigger the included workflow in **Actions → `Dopamine: build and upload`** (`.github/workflows/main.yml`), which provisions `macos-26-intel`, Xcode, Procursus, Theos, `trustcache`, bootstraps, and builds via `gmake NIGHTLY=1`.

---

## Current Status & Limitations

- `terminus.framework` wires `krw_kreadbuf` / `krw_kwritebuf` directly to `libjailbreak` (`gPrimitives`).
- Full on-device jailbreak stability on **iOS 27.0 – 27.2.1** still requires verifying and updating `BaseBin` (`libjailbreak` signatures/offsets, `launchdhook`, `systemhook`, `trustcache`, `ElleKit`) as well as `momentarius` `pmap` offsets and GFX firmware signatures for XNU 27.x.

---

## Credits

- **opa334** — [Dopamine](https://github.com/opa334/Dopamine)
- **0xjohnny & The Revealer Project** — [Terminus](https://github.com/Revealer-team/Terminus)
- **staturnzz & TheRealClarity** — [momentarius](https://github.com/staturnzz/momentarius)

## License

See [LICENSE.md](LICENSE.md).
