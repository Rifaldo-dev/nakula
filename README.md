<p align="center">
  <img src="assets/nakula-logo.svg" alt="Logo Nakula" width="160">
</p>

<h1 align="center">nakula</h1>

<p align="center"><em>Android apps and iOS testing, side by side.</em></p>

Nakula adalah rencana lab perangkat virtual untuk menjalankan aplikasi Android secara umum dan mempermudah pengujian aplikasi iOS buatan sendiri, dalam satu aplikasi desktop.

Namanya diambil dari Nakula, salah satu Pandawa kembar: dua platform yang berjalan berdampingan. Logonya kerbau cap ukiran, kuat dan tenang, digambar satu tinta di atas kertas.

## Status

Masih tahap diskusi dan perancangan. Belum ada rilis yang bisa dipakai.

## Tujuan

- Menjalankan aplikasi Android umum dengan profil perangkat yang bisa diatur.
- Banyak instance dan snapshot, supaya pengujian tidak saling mengganggu.
- Kamera, mikrofon, lokasi, dan sensor virtual untuk kebutuhan pengujian.
- Mode pengujian iOS untuk aplikasi buatan sendiri, supaya iterasi tidak selalu menunggu perangkat fisik.
- Log, rekam layar, dan otomasi pengujian dalam satu tempat.
- Tanpa telemetri.

## Prinsip

Nakula dibangun dari nol dengan pendekatan clean-room: spesifikasi disusun dari dokumentasi publik dan perilaku aplikasi uji, bukan menyalin kode, nama internal, struktur, atau dokumen proyek lain.

Identitas visualnya sengaja terasa kerajinan tangan, kertas dan tinta, bukan tampilan generik.

## Catatan jujur

Menjalankan semua aplikasi iOS App Store modern di luar ekosistem Apple bukan target Nakula. Untuk iOS, fokusnya mempermudah pengujian aplikasi buatan sendiri. Build dan rilis final ke App Store tetap membutuhkan Xcode di macOS dan penandatanganan Apple.

## Identitas

Lihat [docs/IDENTITAS-NAKULA.md](docs/IDENTITAS-NAKULA.md).
