# dbMusic

Fork pribadi dari [Metrolist](https://github.com/MetrolistGroup/Metrolist)
(MetrolistGroup), dilisensikan GPL-3.0 sama seperti proyek aslinya.
Seluruh kredit pembuat asli dipertahankan; lihat LICENSE dan riwayat git.

Perubahan fork ini (13 Des 2026):
- Nama aplikasi: dbMusic (sebelumnya NadaKita, diganti 13 Des 2026 atas pilihan user)
- applicationId: id.nadakita.music (tetap, supaya bisa update di atas NadaKita yang sudah terpasang; juga bisa berdampingan dengan Metrolist asli)
- versionCode: 158
- Ikon launcher baru: piringan hitam meleleh jadi gelombang suara teal/amber
  di latar krem, pilihan user (`androidApp/src/main/res/drawable-nodpi/ic_launcher_foreground.png`,
  adaptive icon dengan latar krem #FBF0DD)
- Warna aksen tema bawaan: amber #FFB300
- Updater bawaan dimatikan (UPDATER_ENABLED=false) supaya tidak tertimpa
  rilis upstream Metrolist

Build APK release:
    ./gradlew :androidApp:assembleRelease
