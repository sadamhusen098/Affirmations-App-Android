# Affirmations App — Android

| | |
|---|---|
| **Nama** | Sadam Husen |
| **NIM** | 452024611109 |
| **Kelas** | TI5A2 |
| **Semester** | 5 |
| **Mata Kuliah** | Pemrograman Perangkat Bergerak (Android) |

## 📱 Deskripsi Aplikasi

Aplikasi **Affirmations** dari modul Google Developer Codelab
[*Membuat Daftar yang Dapat Di-scroll*](https://developer.android.com/codelabs/basic-android-kotlin-compose-affirmations).
Menampilkan kumpulan afirmasi positif (kata-kata penyemangat) beserta gambar
pendukung dalam daftar yang dapat di-scroll secara efisien.

## 🧱 Konsep yang Diimplementasikan

- **LazyColumn** — daftar yang hanya meng-compose item yang terlihat di layar
  (rendering efisien untuk data dalam jumlah banyak)
- **Card** — setiap afirmasi dibungkus dalam Material Card berisi gambar + teks
- **Resources** — 10 gambar (`image1.jpg`–`image10.jpg`) di `res/drawable/` dan
  10 teks afirmasi di `res/values/strings.xml`
- **Model + Datasource** — `Affirmation` (stringResourceId, imageResourceId)
  dan `Datasource.loadAffirmations()` sebagai sumber data
- **ContentDescription** — aksesibilitas: deskripsi gambar diambil dari string resource

## 🎬 Demo Scroll

GIF di bawah menunjukkan daftar dapat di-scroll dengan lancar:

![Demo scroll daftar](demo/scroll_demo.gif)

*Alternatif: [video MP4](demo/scroll_demo.mp4)*

## 🖼️ Screenshot

| Awal daftar | Setelah scroll |
|:---:|:---:|
| ![awal](screenshots/01-list-awal.png) | ![scroll](screenshots/02-list-scroll.png) |

## 🚀 Cara Menjalankan

```bash
./gradlew assembleDebug     # build debug APK
./gradlew installDebug      # install ke emulator/perangkat
```

## 🧪 Verifikasi

- ✅ Aplikasi berjalan tanpa error di emulator (Android 14 / API 34)
- ✅ LazyColumn & Card digunakan (lihat `MainActivity.kt`)
- ✅ Scroll lancar (lihat GIF demo)
- ✅ Release APK signed (keystore lokal, tidak di-commit)
