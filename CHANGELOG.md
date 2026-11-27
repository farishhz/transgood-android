# Changelog TransGood (Android APK & iOS)

Seluruh catatan perubahan rilis publik resmi aplikasi **TransGood** ([transgood.app](https://transgood.app)).

## [1.0.7] & [ios-v1.0.7] — 2026-11-27

- **Momo Cuaca 57 Zona BMKG + Radar Doppler Live:** Cakupan 44 kecamatan DKI Jakarta + 13 koridor Bodetabek (Depok, Bogor, Bekasi, Serpong, Tangerang, Soetta, Cikarang), **Dual Lokasi** (Rumah + Kantor/Kampus), verifikasi live Radar Doppler agar status "Saat Ini" akurat, serta rumus suhu terasa fisik (Steadman).
- **Info Gempa BMKG & Cuaca Tujuan:** Push cepat gempa terasa Jabodetabek (M>=4.5), peringatan angin kencang, dan prakiraan cuaca tujuan di notifikasi **Alarm Peron**.
- **Pengingat Kereta Terakhir & Alert Saldo NFC:** Notifikasi offline 10–30 menit sebelum kereta terakhir stasiun pantauan dan alert otomatis saat saldo kartu transit < Rp10.000.
- **Fokus Armada Rute Terpilih:** Saat memilih satu rute, peta 2D/3D memfokuskan tampilan hanya pada armada rute tersebut agar tracking jauh lebih bersih.
- **Performa & Hemat Kuota:** Startup 30% lebih ringan, cache peta & aset lokal (hemat kuota >85%), auto-pause CCTV di latar belakang, serta banner mode offline.

## [1.0.6] — 2026-11-24

- **BMKG-First 44 Kecamatan & 13 Koridor:** Suhu, kelembapan, angin, dan kondisi cuaca tiap kecamatan diambil langsung dari ADM4 resmi BMKG (tidak lagi menumpang 6 titik kota/kabupaten).
- **Perbaikan Radar & Peringatan Dini:** Menghapus bug *false-dry override* saat tile radar kosong, memperbaiki pembacaan warna radar RainViewer, serta memperbaiki pencocokan poligon Peringatan Dini CAP BMKG.
- **Auto-Refresh & Sinkronisasi Penuh:** Menambah auto-refresh 3 menit dan saat kembali ke aplikasi, tombol refresh memperbarui frame radar, serta Widget & Notifikasi latar memakai endpoint BMKG-first yang sama.

## [ios-v1.0.5] — 2026-11-24 (Prarilis iOS)

- **Rilis perdana TransGood untuk iOS (`TransGood-v1.0.5-ios-unsigned.ipa`):** Membawa peta transit 7 jaringan, Mode Malam, Momo Cuaca, Widget Layar Utama, notifikasi lokal, dan pembaca Kartu NFC (`CoreNFC`).

## [1.0.5] — 2026-11-24

- **Perbaikan Akurasi Cuaca Saat Ini (Momo Cuaca, Widget `4×2` & Notifikasi):** Prakiraan 3-jam BMKG tidak lagi menimpa status *Saat ini* menjadi *Hujan Ringan* ketika radar Doppler (`RainViewer`) dan curah hujan aktual kering.
- **Perbaikan Parsing Jam UTC BMKG (`UTC+7`):** Memperbaiki pembacaan `utc_datetime` BMKG tanpa akhiran zona waktu di perangkat Indonesia supaya slot waktu prakiraan tepat 1:1.

## [1.0.4] — 2026-11-18

- Rilis publik perdana TransGood Android APK.
