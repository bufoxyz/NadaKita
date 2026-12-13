# dbMusic

Fork pribadi dari [Metrolist](https://github.com/MetrolistGroup/Metrolist)
(MetrolistGroup), dilisensikan GPL-3.0 sama seperti proyek aslinya.
Seluruh kredit pembuat asli dipertahankan; lihat LICENSE dan riwayat git.

Perubahan fork ini (13 Des 2026):
- Nama aplikasi: dbMusic (sebelumnya NadaKita, diganti 13 Des 2026 atas pilihan user)
- applicationId: id.nadakita.music (tetap, supaya bisa update di atas NadaKita yang sudah terpasang; juga bisa berdampingan dengan Metrolist asli)
- versionCode: 160
- Ikon launcher baru: piringan hitam meleleh jadi gelombang suara teal/amber
  di latar krem, pilihan user (`androidApp/src/main/res/drawable-nodpi/ic_launcher_foreground.png`,
  adaptive icon dengan latar krem #FBF0DD)
- UI diubah total mengikuti mockup krem retro pilihan user (13 Des 2026):
  skema warna dbMusic eksplisit (latar krem #FBF0DD, permukaan krem terang,
  primary teal #0B6B6B, tertiary amber #D9820B untuk tombol play, teks
  cokelat-hitam), tema terang dan tanpa Material You sebagai bawaan, warna
  wallpaper/artwork tidak menimpa identitas, kartu dan sampul album lebih
  membulat besar, judul ExtraBold playful, tombol play lingkaran amber.
  Varian gelap hangat cokelat-teal-amber tetap tersedia bila user memilih
  tema gelap di pengaturan.
- Perbaikan pemutaran release (13 Des 2026): keep rules R8 untuk bridge
  PoToken WebView, layanan token, dan ekstraksi InnerTubeX di
  androidApp/proguard-rules.pro, supaya pemutaran tidak gagal di build
  release. Judul halaman Tentang diganti "Tentang dbMusic", kredit
  kreator Metrolist tetap dipertahankan.
- Updater bawaan dimatikan (UPDATER_ENABLED=false) supaya tidak tertimpa
  rilis upstream Metrolist

Build APK release:
    ./gradlew :androidApp:assembleRelease
