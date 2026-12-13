# dbMusic

dbMusic adalah fork [Metrolist](https://github.com/MetrolistGroup/Metrolist)
dengan nama, ikon, UI krem retro (latar krem hangat, aksen teal dan
amber, kartu membulat besar, tombol play amber), dan applicationId
(`id.nadakita.music`) sendiri. Kredit penuh untuk MetrolistGroup dan para kontributornya.

Lisensi: GPL-3.0, sama seperti proyek aslinya. Lihat berkas LICENSE di
repo Metrolist upstream.

## Cara build

Repo ini menyimpan patch rebrand (`nadakita.patch`, berbasis commit
upstream `e6d3deda9e29db75fd0b30dab70a06940ae23a2b`) dan workflow GitHub
Actions `.github/workflows/build-nadakita.yml`. Workflow itu mengambil
sumber Metrolist resmi pada commit tersebut, menerapkan patch, lalu
membangun APK release dan mengunggahnya sebagai artifact
`dbMusic-release-apk`.

Detail perubahan rebrand ada di `NADAKITA.md`.
