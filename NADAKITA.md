# NadaKita

Fork pribadi dari [Metrolist](https://github.com/MetrolistGroup/Metrolist)
(MetrolistGroup), dilisensikan GPL-3.0 sama seperti proyek aslinya.
Seluruh kredit pembuat asli dipertahankan; lihat LICENSE dan riwayat git.

Perubahan fork ini (13 Des 2026):
- Nama aplikasi: NadaKita
- applicationId: id.nadakita.music (bisa berdampingan dengan Metrolist asli)
- Ikon launcher baru: equalizer vektor datar amber/teal/putih di latar navy
  (`androidApp/src/main/res/drawable/ic_launcher_foreground.xml`)
- Warna aksen tema bawaan: amber #FFB300
- Updater bawaan dimatikan (UPDATER_ENABLED=false) supaya tidak tertimpa
  rilis upstream Metrolist

Build APK debug:
    ./gradlew :androidApp:assembleDebug
