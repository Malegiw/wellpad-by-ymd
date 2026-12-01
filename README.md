# Wellpad by YMD

Web app untuk merencanakan tapak **wellpad baru** dan **perluasan wellpad eksisting**, dari koordinat sumur, tipe sumur, dan rig yang dipakai.

**Live:** https://malegiw.github.io/wellpad-by-ymd/

## Fitur

- **Dua mode perhitungan**
  - *Wellpad baru*: luas tapak dihitung dari area kerja rig semua sumur + clearance.
  - *Perluasan eksisting*: input poligon tapak eksisting. Hasilnya luas eksisting, luas setelah perluasan, luas tambahan, dan poligon area perluasan.
- **Sistem koordinat**: WGS84 atau ID74, format UTM atau geografis, zona 46–54 N/S. Kalau sistem diganti, semua angka ikut dikonversi. Input DMS (`1°17'45"LU`) dan koma desimal juga terbaca.
- **Sumur**: Producer / CTI, rig 550 HP / 750 HP / Workover, koordinat surface (wellhead) dan subsurface (target/BHL), TVD. Departure, azimuth, inklinasi rata-rata, dan cek spasi antar wellhead dihitung otomatis.
- **Status sumur** (mode perluasan): *Baru*, *Eksisting* (tidak dihitung area rig), *Eksisting – kerja ulang* (dihitung).
- **Parameter rig**: jarak wellhead ke tepi area kerja rig per sisi (depan/akses, belakang, awal baris, akhir baris), orientasi baris (otomatis atau manual), sisi akses, clearance keliling, tambahan perluasan per sisi.
- **Peta**: satelit (Esri) / OpenStreetMap / grid UTM, pilih titik langsung di peta, overlay gambar plot plan.
- **Input cepat**: tempel titik sudut atau daftar sumur langsung dari Excel.
- **Ekspor**: paket ZIP berisi KML (Google Earth), DXF (AutoCAD, koordinat UTM), CSV, dan file proyek `.json`. Tabel koordinat juga bisa disalin untuk ditempel di Excel.
- Urungkan (undo), simpan otomatis di browser, buka/simpan proyek.

## Catatan teknis

- Luas dihitung planimetris pada grid UTM, sama seperti di CAD.
- Transformasi ID74 → WGS84 default: `towgs84 = -24, -15, 5` (EPSG:1248, akurasi ±25 m). Ganti di bagian *Parameter datum* bila proyek punya parameter resmi.
- **Ukuran area kerja rig masih angka contoh.** Sesuaikan dengan layout standar kantor:

  | Rig | Depan | Belakang | Awal | Akhir |
  |---|---:|---:|---:|---:|
  | 550 HP | 30 | 25 | 20 | 20 |
  | 750 HP | 35 | 30 | 25 | 25 |
  | Workover | 20 | 15 | 12,5 | 12,5 |

## Teknologi

Satu file `index.html`, tanpa build step. Pustaka dimuat dari jsDelivr: Leaflet 1.9.4, proj4js 2.12.1, polygon-clipping 0.15.7, JSZip 3.10.1.

## Menjalankan

Buka `index.html` di browser, atau aktifkan GitHub Pages (Settings → Pages → *Deploy from a branch* → `main` / root).
