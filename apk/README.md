# APK files

APK files in this folder are served directly by GitHub Pages.

## Current

- `HikingLife.apk` — HikingLife v1.51.0, signed release (Android 8.0+, ~4 MB)
  - SHA-256: `9d4b20a33c52e13d2d8f8150b4dfddca7c6d5a231367c734b48d85a682f0d5d3`
  - Source asset: HikingLife release `v1.51.0` / `HikingLife-1.51.0.apk`
  - Signing certificate: `CN=HikingLife Release, O=DapDeveloper, C=IT`
  - Certificate SHA-256: `C7:D0:B3:C3:CE:06:6A:D3:56:6B:5C:62:D2:27:DA:92:9A:D2:3B:57:A2:85:2B:7B:2D:07:8D:4D:FC:96:77:01`
  - This stable filename is replaced on each release, so the QR code and
    download links do not change.

The previous `HikingLife-debug.apk` (v1.2.0) was removed. Users upgrading
from it must uninstall once because the signing key changed.

- `PerfectPizza.apk` — PerfectPizza v1.0.5, signed release (Android 8.0+, ~5.0 MB)
  - SHA-256: `2c8cff7ac023909cd8a64be490d1d9dcc4228ce14afe8b0d0ef2b0354e877029`
  - Source: `DapDeveloper/PerfectPizza`, `app-release.apk` from
    `gradlew assembleRelease`
  - Signed with the project release key (RSA 4096, v2/v3 schemes), so future
    versions install over it.
  - Stable filename; replaced on each release.

- `LockScreenButton.apk` — Lock Screen Button v1.0.0, signed release (Android 9.0+, ~1.6 MB)
  - SHA-256: `eee1778c243f2fadc7385d3bbe379a8d8eff0199e6afbb96b7eb44ed6de13a76`
  - Source: `DapDeveloper/LockScreenButton`, release APK built with
    `gradlew assembleRelease` and signed with the project release key.
  - Signing certificate: `CN=Daniel Petrea, OU=DapDeveloper, O=DapDeveloper, C=IT`
  - Certificate SHA-256: `B3:F8:A9:EC:8A:70:85:CB:A8:B0:20:F2:83:FA:11:AC:99:B1:1F:4E:0A:6F:05:46:3C:13:2F:AA:8B:5E:8D`
  - Stable filename; replaced on each release.

- `BikeLife.apk` — BikeLife v1.0.0, signed release (Android 10+, ~4 MB)
  - SHA-256: `53f2169b0356e72fa3f8d9a19820558a966b4a61aa7b94c105874439a4402883`
  - Source asset: BikeLife release `v1.0.0` / `BikeLife-1.0.0.apk`
  - Signed with the project release key (RSA 4096, v2/v3 schemes), so future
    versions install over it.
  - Stable filename; replaced on each release.

- `CarLife.apk` — CarLife v1.0.0, signed release (Android 10+, ~9 MB)
  - SHA-256: `0000000000000000000000000000000000000000000000000000000000000000`
  - Source asset: CarLife release `v1.0.0` / `CarLife-1.0.0.apk`
  - Signed with the project release key (RSA 4096, v2/v3 schemes), so future
    versions install over it.
  - Stable filename; replaced on each release.

## Adding an app

1. Copy the APK here.
2. Add an app card in `apps.html` with a matching `href`.
3. Optionally feature it on `index.html`.
4. Update the SHA-256 checksum in `apps.html`.

Keep each file under 100 MB, the GitHub per-file limit.
