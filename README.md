# RuteKu — Nearest Road Route Finder

Aplikasi web interaktif untuk mencari titik terdekat dari **Kolom A** (titik asal) ke **Kolom B** (kandidat tujuan) berdasarkan **jarak rute jalan raya** (bukan garis lurus).

## Fitur Utama
- Upload file **Excel (`.xlsx` / `.xls`)**, **CSV**, atau **Tempel Langsung** dari Excel.
- Default membaca **Kolom A** (titik asal) dan **Kolom B** (kandidat tujuan) — jumlah baris boleh berbeda dan baris kosong otomatis dilewati.
- Mendukung format 1 sel (`-6.2088, 106.8456`, `-6,2088; 106,8456`, link Google Maps) maupun kolom `Lat` & `Lng` terpisah, serta otomatis menukar koordinat yang terbalik (`lng, lat` → `lat, lng`).
- Pilihan mode rute jalan raya (gratis, tanpa API key):
  - **Mobil (OSRM)** — jalan raya umum termasuk tol.
  - **Motor (Valhalla)** — mode `motorcycle`, bebas tol & mengikuti akses motor.
  - **Mobil Non-Tol (Valhalla)** — menghindari jalan tol.
  - **Jalan Kaki (OSRM)** — rute pejalan kaki.
- Peta interaktif **Leaflet** dengan pilihan layer **Peta Jalan (OpenStreetMap)**, **Satelit (Esri World Imagery)**, dan **Minimal**.
- Export hasil ke **Excel (`.xlsx`)** (2 sheet: `Hasil_Rute_Terdekat` & `Ringkasan`) atau **CSV**, lengkap dengan link langsung ke **Google Maps**.

## Live Demo
Buka lewat GitHub Pages: `https://heruharyatmo1.github.io/ruteku-route-finder/`
