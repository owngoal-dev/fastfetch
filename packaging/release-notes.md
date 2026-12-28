[fastfetch](https://github.com/fastfetch-cli/fastfetch) — the neofetch-like system information tool — built for iOS on custom firmware and installed as `fastfetch`.

## Which one do I download?

The architecture field names the **bootstrap layout, not the CPU**. Both packages carry the same arm64 binary.

| your bootstrap | download |
| -------------- | -------- |
| rootless (Dopamine, palera1n rootless) | `@PACKAGE_ID@_@VERSION@_iphoneos-arm64.deb` |
| roothide (RootHide Dopamine) | `@PACKAGE_ID@_@VERSION@_iphoneos-arm64e.deb` |

Not sure? Ask the device: `dpkg --print-architecture`.

Requires **iOS @MIN_IOS_MAJOR@ or later**. Or add the [OwnGoal Studio repository](https://github.com/owngoal-dev/owngoal-packages) and let your package manager pick.

## Usage

Run `fastfetch` in a terminal on device. Your config goes in `~/.config/fastfetch/config.jsonc`; presets ship in `/usr/share/fastfetch/presets` (under the bootstrap prefix). Packages are counted from dpkg.

## About this build

Upstream [`fastfetch-cli/fastfetch@@UPSTREAM_SHORT@`](https://github.com/fastfetch-cli/fastfetch/commit/@UPSTREAM_REF@) (built verbatim from upstream: native iOS support, automatic bootstrap-path discovery for `<bootstrap>/etc/` and dpkg's `status` across rootless, RootHide, and rootful layouts, iGhostVT terminal and font detection, SpringBoard WM, WMTheme, and PosterKit wallpaper).

Verify your download against `SHA256SUMS`.

**Full changelog**: https://github.com/owngoal-dev/fastfetch/commits/@TAG@
