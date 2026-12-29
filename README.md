# Dashboard Kawasan Industri Negeri Melaka

Papan pemuka GIS interaktif untuk analisis tanah industri Negeri Melaka: industri semasa berbanding kawasan potensi industri (zoning), dengan lot NDCDB, sempadan daerah dan mukim, infrastruktur TNB serta semakan zon penampan perumahan.

## Cara buka

- **Dalam komputer:** muat turun repository ini (Code → Download ZIP), ekstrak, kemudian buka `index.html` dalam Chrome atau Edge. Fail `data.js`, `jata_melaka.png` dan folder `leaflet/` mesti berada dalam folder yang sama.
- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / root. Dashboard akan tersedia di alamat GitHub Pages repository ini.

Peta asas Esri World Imagery memerlukan sambungan internet. Data dan analisis lain berfungsi tanpa internet.

## Kandungan dashboard

- **KPI:** jumlah tanah industri, industri semasa, kawasan potensi, mukim potensi terbesar, dan beza potensi berbanding semasa.
- **Tapisan:** Daerah · Mukim · PBT.
- **Peta:** industri semasa, kawasan potensi, Lot NDCDB (zum 15+), sempadan daerah dan mukim, serta rentis talian TNB, PMU dan PPU (dimatikan secara lalai). Petunjuk lapisan boleh dikecilkan.
- **Klik warna Semasa / Potensi** dalam panel *Pecahan keluasan mengikut mukim* atau *Industri Semasa vs Potensi* untuk menapis peta dan analisis kepada satu kategori.
- **Jenis Industri** (GT2 dan GT3) dan **Trend Pertambahan Kawasan Industri** 2021–2026 (jadual Excel peringkat negeri): graf bar + garis jumlah keluasan setiap tahun dengan kenaikan tahunan dalam kurungan.
- **Slider banding:** semasa (kiri) berbanding potensi (kanan).
- **Semakan infrastruktur sedia ada** (ikon menara): klik satu kawasan industri, pilih jarak buffer (100 m hingga 5 km), dan lihat rentis TNB, PMU serta PPU dalam buffer. Senarai boleh dimuat turun sebagai CSV.
- **Semakan zon penampan** (ikon rumah): klik satu kawasan potensi dan pilih kategori industri. Jika ada perumahan dalam jarak minimum, pembangunan tidak digalakkan.

  | Kategori industri | Zon penampan minimum |
  |---|---|
  | Industri Berisiko Tinggi | 1 km |
  | Industri Berat | 500 m |
  | Industri Sederhana | 250 m |
  | Industri Ringan | 50 m |
  | Industri Kecil Sederhana | 10 m |

## Fail

| Fail | Kandungan |
|---|---|
| `index.html` | Dashboard (HTML, CSS dan JavaScript) |
| `data.js` | Data GIS (WGS84, koordinat dikodkan delta); struktur diterangkan di bahagian atas fail |
| `jata_melaka.png` | Jata Negeri Melaka |
| `leaflet/` | Leaflet 1.9.4 (lesen BSD-2, lihat `leaflet/LICENSE`) |

## Sumber data

Lapisan MapInfo (Cassini, GDM2000) ditukar ke WGS84:

- Industri Guna Tanah (industri semasa) dan Zoning Industri Overall Baru (kawasan potensi). Keluasan industri semasa diselaraskan dengan jadual Excel *Keluasan Industri Bagi Setiap PBT* mengikut PBT dan jenis industri (jumlah 2,768.32 ha); poligon tidak diubah.
- Lot NDCDB PLANMalaysia Melaka (Jan–Jun 2021, PTG). Hanya lot dalam 150 m dari kawasan industri dimasukkan. Maklumat pemilik tidak dimasukkan.
- Sempadan Mukim (warta 17/10/2024). Sempadan daerah dilebur daripada sempadan mukim.
- 4.1.1 Talian Rentis TNB, PMU dan PPU
- Perumahan: lot dalam 1 km dari kawasan potensi, dicantum menjadi kelompok. Hanya nama taman atau kampung disimpan.

Jarak ke infrastruktur dan perumahan dikira tepi ke tepi dalam meter (Cassini GDM2000). Butiran lanjut ada dalam *Nota metodologi* di kaki dashboard.

Sumber: PLANMalaysia Melaka · Bahagian Geospatial Melaka (BGM) · Powered by Melaka Urban Observatory (Melaka UO)
