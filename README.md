# Camera Timestamp, Weather, & Location App (React Native Expo & TypeScript)

Aplikasi kamera berbasis mobile yang menempelkan informasi **waktu (*timestamp*)**, **lokasi (alamat & koordinat GPS)**, serta **temperatur dan kondisi cuaca** secara langsung ke hasil foto lalu menyimpannya ke galeri perangkat. Dibangun menggunakan **React Native Expo**, **TypeScript (`.tsx`)**, **Expo Router**, dan **Open-Meteo API** untuk memenuhi tugas mata kuliah **Pemrograman Mobile**.

## Identitas Proyek
- **Mata Kuliah:** Pemrograman Mobile
- **Dosen Pengampu:** Estiyan Dwipriyoko, S.Kom., M.T.
- **Pengembang:** Fajar Try Sutrasno (`41155050210053` — Teknik Informatika, Kelas C)

---

## Teknologi & Dependensi Utama
- **Framework & Bahasa:** React Native, Expo (Expo Router), & TypeScript (`.tsx`)
- **Kamera:** `expo-camera` (`CameraView` & `useCameraPermissions`)
- **Lokasi & Geocoding:** `expo-location` (GPS & *Reverse Geocoding*)
- **Sumber Data Cuaca:** **Open-Meteo Weather Forecast API** (gratis tanpa *API key*)
- **Watermark & Galeri:** `react-native-view-shot` (`captureRef`) & `expo-media-library/legacy` (`saveToLibraryAsync`)
- **Safe Area:** `react-native-safe-area-context`

---

## Fitur Utama
1. **Pratinjau Kamera & Ganti Kamera:** Menampilkan *live preview* kamera belakang/depan menggunakan `CameraView` lengkap dengan tombol ganti kamera dan tombol *shutter* pengambilan foto.
2. **Timestamp Real-Time:** Menampilkan tanggal dan jam berformat lokal Indonesia (`id-ID`) yang diperbarui otomatis setiap detik.
3. **Deteksi Lokasi & Reverse Geocoding:** Mengambil koordinat GPS (`latitude`, `longitude`) melalui `expo-location` dan menerjemahkannya menjadi nama jalan, kecamatan, dan kota, dilengkapi tombol **Refresh Info**.
4. **Informasi Suhu & Cuaca Otomatis:** Mengambil temperatur (`°C`) dan kode cuaca WMO terkini dari Open-Meteo API sesuai koordinat perangkat, lalu memetakannya ke deskripsi Bahasa Indonesia (*Cerah*, *Cerah Berawan*, *Berawan*, *Berkabut*, *Gerimis*, *Hujan*, *Salju*, *Badai Petir*).
5. **Penggabungan Watermark & Simpan ke Galeri:** Membungkus hasil foto beserta kartu *overlay* informasi dalam satu kontainer, mengekspornya menjadi gambar `.jpg` utuh via `react-native-view-shot`, dan menyimpannya langsung ke galeri perangkat menggunakan `expo-media-library/legacy`.

---

## Struktur Folder
```text
camera-timestamp-app/
├── assets/                  # Aset gambar & ikon aplikasi
├── scripts/                 # Skrip utilitas proyek Expo
├── src/
│   ├── app/
│   │   ├── _layout.tsx      # Konfigurasi layout navigasi Expo Router
│   │   ├── explore.tsx      # Halaman sekunder bawaan template
│   │   └── index.tsx        # Tampilan utama kamera, overlay metadata, & simpan galeri
│   ├── components/          # Komponen UI reusable
│   ├── constants/           # Konstanta tema & konfigurasi
│   ├── hooks/               # Custom React hooks
│   └── global.css           # Gaya global
├── app.json                 # Konfigurasi aplikasi & plugin izin kamera, lokasi, galeri
├── package.json             # Daftar dependensi & skrip NPM
├── tsconfig.json            # Konfigurasi TypeScript
└── README.md                # Dokumentasi proyek
```

---

## Cara Menjalankan Proyek
1. **Clone repositori & instal dependensi:**
   ```bash
   git clone [https://github.com/jayenn11/camera-timestamp-app.git](https://github.com/jayenn11/camera-timestamp-app.git)
   cd camera-timestamp-app
   npm install
   ```
2. **Jalankan server pengembangan Expo:**
   ```bash
   npx expo start
   ```
3. **Buka aplikasi:**
   - Pindai QR code menggunakan **Expo Go** di perangkat iOS/Android.
   - Berikan izin **Kamera**, **Lokasi**, dan **Galeri** saat diminta agar seluruh fitur dapat berjalan optimal.