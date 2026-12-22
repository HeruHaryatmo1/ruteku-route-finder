# RuteKu — Nearest Road Route Finder

Aplikasi web interaktif untuk mencari titik terdekat berdasarkan **jarak rute jalan raya** (bukan garis lurus).

## Fitur Utama
- Upload file **Excel (`.xlsx` / `.xls`)**, **CSV** (koma maupun titik koma `;` + desimal koma Indonesia), atau **Tempel Langsung** dari Excel.
- **Auto-detect cerdas 3 mode kolom:**
  - **Mode `A & B` (Sederhana):** Kolom A = titik asal, Kolom B = kandidat tujuan.
  - **Mode `B & F (A ≠ E)`:** Kolom B = titik awal, Kolom F = titik Far End, dengan aturan **Kolom A ≠ Kolom E**.
  - **Mode `Lat/Lng Pisah` (termasuk format 8 kolom `Subring | Tower ID | Lat | Long | Subring | Tower ID | Lat | Long` & format 10 kolom `Ring1 | Subring | Tower ID | Lat | Long | Ring2 | Subring | Tower ID | Lat | Long`):** otomatis mendeteksi duplikat header (seperti `Long_B` di Kolom D & H), menggabungkan baris duplikat, mengaktifkan **Aturan 1 (`Ref Awal ≠ Ref Far End`)**, dan otomatis mengaktifkan **Aturan 2 (`Ring1 = Ring2`)** bila kolom `Ring1` & `Ring2` tersedia (tanpa tertukar dengan `Subring`).
- Mendukung format 1 sel (`-6.2088, 106.8456`, `-6,2088; 106,8456`, DMS Google Earth `6°12'31.4"S 106°49'37.7"E`, link Google Maps) maupun kolom `Lat` & `Lng` terpisah.
- Pilihan mode rute jalan raya (gratis, tanpa API key):
  - **Mobil (OSRM)** — jalan raya umum termasuk tol.
  - **Motor (Valhalla)** — mode `motorcycle`, bebas tol & mengikuti akses motor.
  - **Mobil Non-Tol (Valhalla)** — menghindari jalan tol.
  - **Jalan Kaki (OSRM)** — rute pejalan kaki.
- Peta interaktif **Leaflet** dengan layer **Peta Jalan (OpenStreetMap)**, **Satelit (Esri World Imagery)**, dan **Minimal**.
- **3 Format Output:**
  - **Excel (`.xlsx`)** — 2 sheet (`Hasil_Rute_Terdekat` & `Ringkasan`).
  - **KMZ (Google Earth)** — berisi folder **Rute Jalan Raya** (garis polyline mengikuti jalan asli), **Titik Awal**, dan **Titik Far End** lengkap dengan popup detail & link Google Maps. *(Otomatis fallback ke `.kml` bila JSZip tidak termuat.)*
  - **CSV** — kompatibel langsung dengan Excel.

## Live Demo
Buka lewat GitHub Pages: https://heruharyatmo1.github.io/ruteku-route-finder/

## Versi Google Colab (Jalur Motor — untuk Data Besar)
Cocok untuk file besar (**3.000 – 100.000+ baris**) tanpa membebani RAM laptop, lengkap dengan **auto-save & resume**, default **Motor (Valhalla — bebas tol)**, semua aturan sama (`Ref ≠` & `Ring1 = Ring2`), dan output **Excel (`.xlsx`) + CSV + KMZ**:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HeruHaryatmo1/ruteku-route-finder/blob/main/RuteKu_Motor_Google_Colab.ipynb)

