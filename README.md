# RuteKu — Nearest Road Route Finder

Aplikasi web interaktif untuk mencari titik terdekat berdasarkan **jarak rute jalan raya** (bukan garis lurus).

## Fitur Utama
- Upload file **Excel (`.xlsx` / `.xls`)**, **CSV**, atau **Tempel Langsung** dari Excel.
- **2 Mode Kolom Siap Pakai (plus Lat/Lng Terpisah):**
  - **Mode `A & B` (Sederhana):** Kolom A = titik asal, Kolom B = kandidat tujuan.
  - **Mode `B & F (A ≠ E)`:** Kolom B = titik awal, Kolom F = titik Far End, dengan **Kolom A** (Ref Awal) **tidak boleh sama** dengan **Kolom E** (Ref Far End) — pasangan yang sama otomatis dilewati!
  - Otomatis mendeteksi format B & F jika file Excel/CSV memiliki ≥ 6 kolom.
- Mendukung format 1 sel (`-6.2088, 106.8456`, `-6,2088; 106,8456`, DMS Google Earth `6°12'31.4"S 106°49'37.7"E`, link Google Maps) maupun kolom `Lat` & `Lng` terpisah.
- Pilihan mode rute jalan raya (gratis, tanpa API key):
  - **Mobil (OSRM)** — jalan raya umum termasuk tol.
  - **Motor (Valhalla)** — mode `motorcycle`, bebas tol & mengikuti akses motor.
  - **Mobil Non-Tol (Valhalla)** — menghindari jalan tol.
  - **Jalan Kaki (OSRM)** — rute pejalan kaki.
- Peta interaktif **Leaflet** dengan layer **Peta Jalan (OpenStreetMap)**, **Satelit (Esri World Imagery)**, dan **Minimal**.
- Export hasil ke **Excel (`.xlsx`)** (2 sheet: `Hasil_Rute_Terdekat` & `Ringkasan`, lengkap dengan `Ref Awal (A)`, `Ref Far End (E)`, dan jumlah kandidat yang diskip) atau **CSV**.

## Live Demo
Buka lewat GitHub Pages: https://heruharyatmo1.github.io/ruteku-route-finder/
