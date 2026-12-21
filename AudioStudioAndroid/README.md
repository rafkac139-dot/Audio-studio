# Audio Studio Android

Aplikasi Android offline untuk memilih audio, mengatur bass, treble, echo, kecepatan, volume, lalu mengekspor hasil sebagai WAV PCM.

## Fitur
- Pilih file audio melalui pemilih file Android.
- Pemrosesan efek berbasis Web Audio API secara lokal.
- Ekspor WAV tanpa tag metadata ID3 dari file sumber.
- Hasil disimpan ke folder Download.

## Membuat APK
Buka folder ini di Android Studio (Giraffe atau lebih baru), biarkan Gradle melakukan sync, lalu pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

Alternatif: unggah folder proyek ke repository GitHub. Workflow `.github/workflows/build.yml` dapat dijalankan melalui tab Actions (Build Android APK). APK debug akan tersedia sebagai artifact.

## Batasan
- Ekspor WAV saja; file WAV biasanya lebih besar dari MP3.
- Format input tergantung decoder audio Android WebView.
- Metadata sumber tidak disalin ke file hasil karena audio didekode dan dirender ulang.
- Tidak menghapus hak cipta, watermark audio, atau menjamin lolos Content ID.
