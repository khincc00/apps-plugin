# Streamover Studio 1.2.0

- **Kategori:** App · Video
- **Platform:** macOS 14.4+ (Apple Silicon) · Windows 10/11 (64-bit)
- **Download:** [streamover-studio-v1.2.0](https://github.com/khincc00/apps-plugin/releases/tag/streamover-studio-v1.2.0)

Satu aplikasi untuk live dan rekam: scene dan sumber, mixer dan efek suara, overlay, musik dari request penonton,
riwayat chat **TikTok** dan **YouTube**, kamera virtual, dan AI yang ikut ngobrol. Semua panel bebas disusun.

## File installer
- `StreamoverStudio-1.2.0-macOS.dmg`: signed Developer ID + notarized Apple
- `StreamoverStudio-1.2.0-Windows-Setup.exe`: installer x64 (belum ditandatangani Authenticode; SmartScreen: More info → Run anyway)

## Baru di 1.2.0
- **Potong**: potong gambar, video, overlay, atau kamera dengan mengisi pikselnya, atau seret garis tepinya di preview. Ada di panel Visual.
- **Mask bisa digeser**: posisi dan ukuran mask gambar diatur di preview, dan satu sumber bisa memakai sampai 8 mask.
- **Garis tepi pas di gambar**: garis sumber selalu mengikuti bentuk gambarnya, tanpa ruang kosong. Kamera baru tampil utuh sesuai bentuknya.
- Scene dan license dari versi sebelumnya tetap berlaku, tanpa aktivasi ulang. Kalau kembali ke 1.1.0, potongan dan mask yang dibuat di 1.2.0 bisa hilang.

## Baru di 1.1.0
- **Studio Mode**: kanvas tegak dan mendatar sekaligus. TikTok bisa tegak dan YouTube mendatar di waktu yang sama, dan rekamannya jadi dua berkas.
- **Video sebagai sumber**: MP4, MOV, dan M4V, dengan jeda, ulang, geser waktu, volume, dan kecepatan 0,25x sampai 4x.
- **Mask dan blend gambar**: Alpha Mask, Multiply, Addition, Subtraction, dan mode blend per sumber.
- **Efek shader**: pasang file `.shader`, `.effect`, `.hlsl`, dan LUT `.cube`. Plugin berbentuk program (`.dll`, `.plugin`) tidak didukung.
- **Popup chat**: jendela chat yang selalu di atas untuk dibaca saat main game. Tidak ikut di rekaman, siaran, atau screenshot, dan bisa dikunci supaya klik mouse menembus ke game.
- **Update dari dalam aplikasi**: diperiksa saat dibuka, lalu pilih **Update sekarang** atau **Nanti**.
- Scene dan license dari versi sebelumnya tetap berlaku, tanpa aktivasi ulang.

## Cara install
1. macOS: drag "Streamover Studio" ke Applications. Windows: jalankan Setup lalu ikuti langkahnya. Dari versi sebelumnya: tutup dulu aplikasinya, lalu pasang versi ini di atasnya.
2. Buka Streamover Studio, klik **Aktifkan**, lalu pilih **Coba gratis 1 hari** atau masukkan license key (XXXX-XXXX-XXXX-XXXX). 1 key = 1 komputer.
   Sebelum aktif, isinya bisa dilihat dan diatur; live, rekam, dan kamera virtual terkunci.
3. Izinkan kamera, mikrofon, dan rekam layar saat diminta.
4. Pengaturan > Siaran: tambahkan TikTok atau YouTube, isi Server URL dan Stream Key.
5. Riwayat Chat: isi username TikTok atau @channel YouTube, lalu Sambung.

## Pilihan license
| Pilihan | Lama |
|---|---|
| Coba gratis | 1 hari, sekali per komputer, tanpa key |
| Harian | 1 hari |
| Mingguan | 7 hari |
| Bulanan | 30 hari |
| Tahunan | 365 hari |
| Selamanya | tidak habis |

- Masa aktif dihitung sejak key pertama kali diaktifkan. Saat diperpanjang, key-nya tetap sama.
- Bulanan dan tahunan masih bisa dipakai 3 hari sesudah habis. Harian dan mingguan langsung terkunci.
- Beli key: [khincreator.com](https://khincreator.com/#contact)

## Musik ikut di rekaman dan siaran
Di tab Audio, channel musik harus memakai sumber **Audio Mac (semua aplikasi)**, atau **Semua suara PC** di Windows. Ini bawaannya, dan tidak butuh BlackHole atau VB-Cable. Matikan **Headphone** di channel itu supaya suaranya tidak dobel.

## Kebutuhan
- Internet untuk aktivasi. Coba gratis dan langganan juga dicek ke server secara berkala; key selamanya tidak.
- Windows: RAM 8 GB dan kartu grafis Direct3D 10 atau lebih baru. PC lama otomatis memakai mode Ringan.
- Kamera virtual "Streamover Studio" sudah termasuk. Di Mac: Pengaturan > Kamera Virtual, pasang, lalu izinkan di System Settings.
- Studio Mode membuat dan mengirim dua gambar sekaligus, jadi butuh kartu grafis. Tanpa kartu grafis gambarnya patah.
- Popup chat di Windows: pakai mode **Borderless** atau **Windowed Fullscreen** di game. Butuh Windows 10 versi 2004 atau lebih baru supaya tidak ikut tertangkap.
- Video HEVC di Windows butuh ekstensi video HEVC dari Microsoft.
