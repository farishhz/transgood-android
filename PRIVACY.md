# Privasi & Izin Aplikasi — TransGood Android

TransGood dirancang sebagai pendamping perjalanan komuter tanpa akun dan tanpa iklan.

## Izin Android yang Digunakan
1. **Akses Internet (`INTERNET`, `ACCESS_NETWORK_STATE`)**  
   Mengambil jadwal terbaru KRL/GTFS, prakiraan cuaca BMKG/Open-Meteo &amp; radar hujan RainViewer untuk 44 kecamatan DKI Jakarta, serta menampilkan peta dasar dan aliran CCTV lalu lintas yang dipilih pengguna.
2. **Lokasi (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`) — Opsional**  
   Digunakan secara lokal di perangkat ketika pengguna mengetuk tombol pencarian stasiun/halte terdekat. Kecamatan pantauan Momo Cuaca dipilih oleh pengguna (atau dilewati) dan disimpan lokal di perangkat.
3. **Notifikasi, Getar &amp; Alarm Terjadwal (`POST_NOTIFICATIONS`, `VIBRATE`, `FOREGROUND_SERVICE`, `WAKE_LOCK`, `SCHEDULE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`)**  
   Digunakan hanya bila pengguna mengaktifkan alarm naik/turun stasiun melalui `BoardingAlarmService`, atau menyalakan pengingat cuaca Momo Cuaca di latar belakang (`MomoWeatherSyncWorker`, `MomoWeatherAlarmReceiver`, `MomoWeatherBootReceiver`) yang tetap berjaga setelah perangkat dinyalakan ulang.
4. **Pemasangan Pembaruan (`REQUEST_INSTALL_PACKAGES`)**  
   Hanya dipakai ketika pengguna mengetuk tombol **Cek Pembaruan** / **Update Sekarang** dan menyetujui unduhan rilis resmi di dalam aplikasi (dengan verifikasi sertifikat penandatangan).
5. **Akses NFC (`NFC`) — Opsional**  
   Digunakan secara lokal di perangkat untuk membaca saldo dan riwayat transaksi kartu uang elektronik pada tab **Kartu** tanpa akun dan tanpa mengunggah data kartu ke server.

## Penafian Afiliasi
TransGood ([transgood.app](https://transgood.app)) adalah proyek independen dan tidak berafiliasi dengan PT KCI, PT MRT Jakarta, PT LRT Jabodebek, PT KAI, PT KCIC, PT Transportasi Jakarta, maupun BMKG. Informasi jadwal bersumber dari feed GTFS TransJakarta, API Comuline, jadwal publik KAI &amp; KCIC Whoosh, peta dasar © kontributor OpenStreetMap, serta prakiraan &amp; peringatan dini cuaca dari API terbuka BMKG, Open-Meteo, dan RainViewer.
