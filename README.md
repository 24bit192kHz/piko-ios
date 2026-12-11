# Piko for iOS

[العربية](README.ar.md) | **English**

Piko Plus's rules on the iPhone: Twitter's blue bird and names, and the same filters as
[Piko Plus for Android](https://github.com/24bit192kHz/piko-android), from the same Rust core and
settings. Ads, paid partnerships and promoted modules hidden; framed country flags next to names
and posts from the countries you block hidden; muted words and quotes; unfollowed threads; a
download button on every post; Grok and upsells gone. It runs next to
[NeoFreeBird](https://github.com/NeoFreeBird/app), which handles the look, video downloads and the rest.

**[Install](https://24bit192khz.github.io/piko-plus/)**: open the page on your iPhone; it shows the
shortest way for your device.

## Install

The app is an `.ipa` (X 12.50 + NeoFreeBird 7.4.0 + Piko), on the
[releases page](../../releases/latest). iOS only runs apps signed for your device, so it goes in
through one of these:

| You have | Steps | Updates |
|---|---|---|
| **TrollStore** | Tap "Install with TrollStore" on the page. | Tap it again for a new version. |
| **SideStore** (or AltStore) | Tap "Add to SideStore" on the page, then Piko → Install. | SideStore shows each new version under Updates. |
| **Nothing yet, iOS 27 or later** | Install [SideInstaller](https://sideinstaller.net), which sets up SideStore on the phone with no computer, then the row above. | as above |
| **Nothing yet, iOS 17.4 to 26** | Set up SideStore once with a computer ([guide](https://docs.sidestore.io/docs/installation/prerequisites)), then the SideStore row. | as above |

A free Apple account signs apps for 7 days. SideStore renews them on the phone; to never think about
it, add a Shortcuts automation: **Shortcuts → Automation → New → Time of Day** (daily, Run
Immediately) **→ SideStore: Refresh All Apps**.

Coming from the official X app: delete it first (the bundle ID is the same), or log in with the
login token exported from Piko on Android (Piko → Backup and restore).

**Settings:** long-press the bird at the top of Home → NeoFreeBird's settings → **Piko**.

## Build

```sh
git clone --recursive https://github.com/24bit192kHz/piko-ios
cd piko-ios
ios/build-ios.sh path/to/decrypted-X-12.50.ipa   # → ios/out/*.ipa and ios/altsource.json
```

Needs [Theos](https://theos.dev) with the iOS SDK, [cyan](https://github.com/asdfzxcvbn/pyzule-rw),
Rust with the `aarch64-apple-ios` target and Python 3. `core/`, `spec/`, `scripts/` and `patches/` are
links into the `piko-android` submodule: the rules, settings and strings are written once, there, and
both apps are generated from them. Details, parity with Android and the speed comparison with the
official app: [ios/README.md](ios/README.md), [ios/PARITY.md](ios/PARITY.md),
[ios/probe/RESULTS.md](ios/probe/RESULTS.md).

## Credits

[crimera/piko](https://github.com/crimera/piko), [NeoFreeBird](https://github.com/NeoFreeBird/app),
[SideStore](https://sidestore.io), [Control Panel for Twitter](https://github.com/insin/control-panel-for-twitter),
[DeepFilterNet](https://github.com/Rikorose/DeepFilterNet), [Silero VAD](https://github.com/snakers4/silero-vad).

## License

[GNU General Public License v3](https://www.gnu.org/licenses/gpl.html) or later.
