# Mobile Karyana POS — Releases

Official Android APK distribution artifacts for **Mobile Karyana POS** (`com.hsservices.karyana_pos`).

- **Latest Version:** `v1.0.0` (Build `1`)
- **Artifact:** `MobileKaryanaPOS_v1.0.0.apk`
- **Manifest:** `version.json`
- **Checksums:** `CHECKSUMS.sha256`

## Installation
- **Fresh Install:**
  ```powershell
  adb install "MobileKaryanaPOS_v1.0.0.apk"
  ```
- **Upgrade (Preserves Local SQLite Data):**
  ```powershell
  adb install -r "MobileKaryanaPOS_v1.0.0.apk"
  ```
  Or tap the `.apk` directly on the Android device (enable *Install unknown apps* if prompted).

## Checksum Verification
```powershell
Get-FileHash .\MobileKaryanaPOS_v1.0.0.apk -Algorithm SHA256
```
Compare the output against `CHECKSUMS.sha256` and `version.json`.

## Known Limitations
- Current `v1.0.0` APK is signed with the Android debug keystore (`signingConfigs.debug`); upgrading to a future production-signed APK will require uninstalling the debug-signed build first (back up data before uninstalling).
