# Wellpad by YMD

Web app untuk merencanakan tapak **wellpad baru** dan **perluasan wellpad eksisting** dari koordinat sumur, tipe sumur, dan rig yang dipakai. Satu proyek bisa berisi banyak wellpad.

**Live:** https://malegiw.github.io/wellpad-by-ymd/

## Fitur

- **Proyek multi-wellpad**: tiap wellpad punya mode sendiri.
  - *Wellpad baru*: luas tapak dihitung dari area kerja rig semua sumur + clearance.
  - *Perluasan eksisting*: masukkan poligon tapak eksisting. Hasilnya luas eksisting, luas setelah perluasan, luas tambahan, dan poligon area perluasan.
  - Ringkasan proyek menampilkan luas per wellpad dan totalnya.
- **Impor KMZ/KML** (Google Earth): peran tiap folder bisa dipilih (surface, target/subsurface, sumur CTI eksisting, tapak eksisting, referensi, atau abaikan).
  - Target dicocokkan ke surface lewat nama atau nomor akhir (`P05` ↔ `P_PUNC30_05`).
  - Sumur dikelompokkan jadi wellpad berdasarkan jarak.
  - Overlay rig bernama `W_<sumur>` dipakai untuk arah akses dan jenis rig.
  - Poligon dan jalur pipa ditampilkan sebagai referensi.
- **Impor Excel/CSV**: header dikenali otomatis (Name/Well, Easting/Northing, Sub Surface/Target, Type, Rig, Status, TVD, Zone, Existing Well). Sumur dikelompokkan per kolom *Existing Well* bila ada. Tabel juga bisa langsung ditempel dari Excel.
- **Sistem koordinat**: WGS84 atau ID74, format UTM atau geografis, zona 46–54 N/S. Kalau sistem diganti, semua angka ikut dikonversi. Input DMS (`1°17'45"LU`) dan koma desimal juga terbaca.
- **Sumur**: Producer / CTI, rig 550 HP / 750 HP / Workover, status Baru / Eksisting / Kerja ulang, koordinat surface dan target, TVD. Departure, azimuth, dan inklinasi rata-rata dihitung otomatis.
- **Aturan slot sumur** (default 8 × 8 m, dalam arah layout rig): slot sumur baru tidak boleh bertumpuk dengan sumur eksisting maupun sumur baru lain. Slot ditampilkan di peta dan diberi peringatan bila bertumpuk.
- **MTO pekerjaan sipil tapak**: pembersihan lahan, kupasan humus, timbunan, perkerasan sirtu/laterit, geotekstil, saluran drainase keliling, cellar, dan angkur guy wire. Parameter bisa diubah; tebal lapisan masih angka contoh.
- **Area kerja rig**: jarak wellhead ke tepi area kerja (depan/akses, belakang, kiri, kanan) plus tambahan depan, diputar sesuai arah akses. Bentuk tapak bisa persegi atau gabungan area rig. Tersedia juga clearance keliling dan tambahan perluasan per sisi.
- **Peta**: satelit (Esri) / OpenStreetMap / grid UTM, pilih titik langsung di peta, overlay gambar plot plan.
- **Ekspor Excel (.xlsx) rapi**: sheet Ringkasan, MTO (dengan rumus yang mengacu ke sheet Parameter), Sumur, Koordinat, dan Parameter.
- **Ekspor lain**: paket ZIP berisi Excel, KML, DXF (AutoCAD, koordinat UTM), CSV, dan file proyek `.json`.
- Setiap bagian dan kartu sumur bisa dilipat.
- **DEM / kontur tanah**: impor GeoTIFF (DEMNAS, LiDAR DTM, atau DEM lain; WGS84 geografis/UTM, ID74/DGN95 UTM). Hasilnya kontur dan warna elevasi di peta, elevasi tanah per wellpad, elevasi rencana (rata-rata/tertinggi + x, atau manual), serta volume timbunan dan galian (dihitung dari tanah setelah dikupas sampai dasar perkerasan). Hanya area sekitar proyek yang disimpan. DEMNAS/DEM global untuk screening, bukan BOQ.
- Urungkan (undo), simpan otomatis di browser, buka/simpan proyek.

## Parameter rig

| Rig | Depan | Belakang | Kiri | Kanan | Tambahan depan | Sumber |
|---|---:|---:|---:|---:|---|---|
| 550 HP | 40 | 35 | 41,5 | 29 | 5 m × 48 m dari kiri | Layout PDSI 550HP #52 |
| 750 HP | 45 | 40 | 45 | 32 | – | angka contoh |
| Workover | 20 | 15 | 12,5 | 12,5 | – | angka contoh |

Jarak dibaca pada gambar layout dengan akses jalan di bawah. Lebar tambahan depan (48 m) diukur dari gambar, bukan dari label dimensi.

## Catatan teknis

- Luas dihitung planimetris pada grid UTM, sama seperti di CAD.
- Transformasi ID74 → WGS84 default: `towgs84 = -24, -15, 5` (EPSG:1248, akurasi ±25 m). Ganti di bagian *Parameter datum* bila proyek punya parameter resmi.
- Data proyek tidak disimpan di repo ini. Data hanya tersimpan di browser pengguna dan di file `.json` yang diunduh.

## Teknologi

Satu file `index.html`, tanpa build step. Pustaka dimuat dari jsDelivr: Leaflet 1.9.4, proj4js 2.12.1, polygon-clipping 0.15.7, JSZip 3.10.1, SheetJS 0.18.5 (impor Excel), ExcelJS 4.4.0 (ekspor Excel), dan geotiff.js 2.1.3 (impor DEM); tiga pustaka terakhir dimuat saat dibutuhkan.

## v2.6 — trafo pad, batas BMN (Ler/Li), radius rig
- **Trafo (XMER) pad** per wellpad: trafo eksisting (koordinat titik tengah, tempel, peta, atau KMZ) dan trafo baru. Setiap producer baru otomatis diusulkan satu trafo baru (default 12 × 5 m, jarak 1 m) yang bisa ditetapkan lalu digeser; trafo baru ikut luas tapak (opsional). Cek trafo eksisting bertumpuk area rig dan radius trafo–wellhead (default 14 m).
- **Batas lahan BMN**: poligon dari tempel tabel X,Y atau KMZ. Area tapak baru/perluasan di dalam BMN = **Ler**, di luar BMN = **Li** (perlu pembebasan) — tampil di peta, ringkasan, MTO, Excel, KML, DXF.
- **Radius rig** (default 50 / 100 m) dari sumur bor baru dan **objek sekitar** (rumah warga, makam, fasum): peringatan bila masuk radius.
- **CTI & utilitas**: MTO dress-up tapak eksisting (CTI), jalan akses (panjang × lebar), flowline/WI line, kabel U/G, power line, tiang.

## v2.7 — daftar proyek
- Tombol **Proyek** di header: daftar semua proyek tersimpan di perangkat (buka, + proyek baru, duplikat, hapus dengan konfirmasi, lihat contoh, buka file).
- Setiap proyek (termasuk DEM-nya, disimpan di IndexedDB) tersimpan otomatis; data versi lama dipindahkan otomatis ke daftar.
- Data contoh tidak disimpan; tombol **Hapus contoh, mulai baru** di bawah hasil.
- Impor KMZ “Jadi proyek baru” membuat proyek terpisah; membuka file .json menambah proyek ke daftar.

## v2.8 — template Excel proyek
- **Unduh template Excel** (bagian Sumur → Impor Excel, atau panel Proyek): sheet Petunjuk, Proyek, Wellpad, Sumur, Tapak eksisting, Trafo, Batas BMN, Objek sekitar — dengan dropdown pilihan.
- Impor file template (atau file “Unduh Excel” dari app yang sudah diedit) → jadi proyek baru lengkap. Daftar sumur satu sheet (format lama) tetap bisa.

## v2.9 — tampilan baru, bahasa ID/EN, tautan DEMNAS
- Tampilan mengikuti token desain Arc (uiarc.dev) dan gerak beUI (beui.dev): permukaan netral, aksen hanya untuk pilihan aktif, segmented control dengan pill yang meluncur, tab dengan garis bawah yang mengikuti bagian aktif, buka-tutup bagian yang halus, modal dan toast mengambang.
- Tombol **ID / EN** di header (seluruh antarmuka, angka mengikuti format bahasa).
- **DEMNAS untuk area proyek**: nama tile dihitung otomatis dari koordinat proyek (grid NLP BIG 1:50.000), tautan ke portal DEMNAS, salin nama tile dan titik tengah.
- Impor DEM bisa beberapa tile sekaligus (digabung otomatis).
