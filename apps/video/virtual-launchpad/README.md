# Virtual Launchpad 1.1.0

- **Kategori:** App · Video
- **Platform:** macOS 11+ (Apple Silicon) · Windows 10/11 (64-bit) · Android (remote)
- **Download:** [virtual-launchpad-v1.1.0](https://github.com/khincc00/apps-plugin/releases/tag/virtual-launchpad-v1.1.0)

Launchpad virtual untuk live stream di OBS: ganti scene, mute/unmute mic, start/stop stream dan rekam,
putar efek suara, kirim MIDI ke Advanced Scene Switcher. Bisa ditekan dari HP Android lewat Wi-Fi yang sama.

## File installer
- `VirtualLaunchpad-1.1.0-macOS.dmg` — signed Developer ID + notarized Apple
- `VirtualLaunchpad-1.1.0-Windows-Setup.exe` — installer x64 (belum ditandatangani Authenticode; SmartScreen: More info → Run anyway)
- `VirtualLaunchpad-1.1.0-Android.apk` — remote dari HP (PC/Mac harus menjalankan Virtual Launchpad di Wi-Fi yang sama)

## Cara install
1. macOS: drag "Virtual Launchpad" ke Applications. Windows: jalankan Setup lalu ikuti langkahnya.
2. Buka Virtual Launchpad, masukkan license key (XXXX-XXXX-XXXX-XXXX) → Aktifkan. 1 key = 1 komputer.
3. OBS: Tools → WebSocket Server Settings → Enable. Kalau Authentication aktif, klik **Isi password OBS** di aplikasi.
4. Android: pasang APK, buka, lalu isi IP PC/Mac. Mac: pilih **Allow** saat diminta izin jaringan lokal.
5. Windows + Advanced Scene Switcher: pasang loopMIDI dan buat port bernama **Virtual Launchpad**.
