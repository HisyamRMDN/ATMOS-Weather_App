# 🌤️ Atmos — Weather App

![Atmos Weather App Mockup](./assets/images/atmos-mockup.png)

<div align="center">
<p><a href="https://weather-app-inky-gamma-s8d221ys9n.vercel.app/#/current-location" target="_blank">Lihat demo langsung</a></p>
</div>

Sebuah aplikasi web cuaca modern dan responsif yang menyajikan informasi cuaca secara real-time. Aplikasi ini memanfaatkan **OpenWeatherMap API** untuk menampilkan suhu saat ini, kondisi cuaca, grafik tren suhu 24 jam, kualitas udara, serta prakiraan cuaca per jam dan 5 hari ke depan untuk berbagai kota di seluruh dunia.

## ✨ Fitur Utama

- **🌍 Cuaca Berdasarkan Lokasi Saat Ini**: Mendeteksi lokasi pengguna secara otomatis (menggunakan Geolocation API) untuk menampilkan cuaca lokal.
- **🔍 Pencarian Kota Global**: Pengguna dapat mencari cuaca dan prakiraan cuaca di kota mana pun di seluruh dunia.
- **📈 Live Conditions (Grafik 24 Jam)**: Visualisasi tren suhu 24 jam ke depan menggunakan Chart.js.
- **📅 Prakiraan Cuaca Lengkap**: Menampilkan prakiraan cuaca per jam (`Today At`) dan prakiraan 5 hari ke depan.
- **🌡️ Today's Highlights & Air Quality**: Menampilkan indeks kualitas udara (`PM`, `SO2`, `NO2`, `O3`), `Sunrise & Sunset`, kelembapan, tekanan udara, jarak pandang, dan `Feels Like`.
- **💡 Today's Advice**: Rekomendasi otomatis untuk aktivitas outdoor, persiapan, dan kesehatan berdasarkan kondisi cuaca.
- **📱 Desain Responsif**: Antarmuka glassmorphism yang menyesuaikan secara dinamis di perangkat seluler, tablet, maupun desktop.

## 🛠️ Teknologi yang Digunakan

Aplikasi ini dibangun menggunakan teknologi web standar tanpa framework (Vanilla), sehingga sangat ringan dan cepat:

- **HTML5** - Struktur halaman web.
- **CSS3** - Penataan gaya (styling) dengan desain kustom yang bersih.
- **Vanilla JavaScript** - Logika aplikasi, manipulasi DOM, dan integrasi API (`fetch`).
- **OpenWeatherMap API** - Sumber data cuaca.

## 📂 Struktur Direktori

Berikut adalah struktur file dan folder dalam proyek ini:

```text
Weather-app/
├── api/
│   └── weather.js               # Serverless proxy untuk OpenWeatherMap API
├── assets/
│   ├── css/
│   │   └── style.css            # Styling utama & Glassmorphism design system
│   ├── font/
│   │   └── material-symbol-rounded.woff2
│   ├── images/
│   │   ├── atmos-mockup.png     # Preview mockup aplikasi
│   │   └── weather_icons/       # Asset ikon kondisi cuaca SVG/PNG
│   └── js/
│       ├── api.js               # Service layer API
│       ├── app.js               # Main Controller & DOM Manipulation
│       ├── module.js            # Helper utilitas (Konversi tanggal, waktu, unit)
│       ├── particles.js         # Engine partikel HTML5 Canvas 2D
│       └── route.js             # Client-side hash routing system
├── .env.example                 # Template environment variable untuk API Key
├── index.html                   # Entry point aplikasi
├── favicon.svg                  # Brand favicon
└── README.md                    # Dokumentasi teknis proyek
```

## 🚀 Cara Menjalankan Secara Lokal (Getting Started)

Untuk menjalankan proyek ini di komputer Anda, ikuti langkah-langkah berikut:

### 1. Clone Repositori

Clone proyek ini ke dalam mesin lokal Anda menggunakan Git:

```bash
git clone https://github.com/username-anda/Weather-app.git
cd Weather-app
```

### 2. Dapatkan API Key OpenWeatherMap

Aplikasi ini memerlukan API Key agar dapat menarik data cuaca.

- Kunjungi [OpenWeatherMap](https://openweathermap.org/api) dan buat akun gratis.
- Buka dashboard Anda dan dapatkan **API Key**.

### 3. Konfigurasi API Key

Buka file `assets/js/api.js` (atau tempat konfigurasi API Anda berada) di teks editor favorit Anda (seperti VS Code).

- Cari variabel penyimpan API Key (biasanya bernama `api_key` atau serupa).
- Masukkan API Key Anda:

```javascript
const api_key = "MASUKKAN_API_KEY_ANDA_DI_SINI";
```

### 4. Jalankan Aplikasi

Karena aplikasi ini menggunakan modul JavaScript (`type="module"`), Anda tidak bisa membukanya langsung dengan klik dua kali (protokol `file://`). Anda harus menjalankannya melalui local server.

- **Menggunakan VS Code**: Instal ekstensi [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer). Klik kanan pada `index.html` dan pilih **"Open with Live Server"**.
- **Menggunakan Python (Alternatif)**: Buka terminal/command prompt di dalam folder proyek, lalu ketik `python -m http.server 8000`. Kemudian buka browser di `http://localhost:8000`.

## 🤝 Kontribusi

Kontribusi selalu diterima! Jika Anda ingin menambahkan fitur baru, memperbaiki bug, atau meningkatkan desain UI, silakan lakukan langkah berikut:

1. Fork repositori ini.
2. Buat branch fitur Anda (`git checkout -b fitur/FiturKeren`).
3. Commit perubahan Anda (`git commit -m 'Menambahkan fitur keren'`).
4. Push ke branch (`git push origin fitur/FiturKeren`).
5. Buat sebuah **Pull Request**.

---
