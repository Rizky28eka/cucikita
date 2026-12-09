<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Cucikita: laundry kiloan dan satuan, dari timbang sampai antar

[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](#tech-stack)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)](#tech-stack)
[![Ktor](https://img.shields.io/badge/Ktor-087CFA?style=flat-square&logo=ktor&logoColor=white)](#tech-stack)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](#tech-stack)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](#tech-stack)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white)](#tech-stack)

Cucikita mengelola satu usaha laundry: tiket berbarcode per item, tahap pengerjaan, layanan kiloan dan satuan, layanan ekspres, jemput dan antar, paket langganan, klaim kerusakan, dan deposit pelanggan. Kasir menerima cucian, menimbang atau menghitung, lalu mencetak tiket dan label barcode; operator memindai item di setiap tahap; pelanggan menerima tautan pelacakan. Jemput dan antar dijadwalkan dan dirutekan, dan pembayaran bisa memakai paket atau deposit.

**Bentuk produk:** aplikasi Android native untuk kasir, operator, dan kurir, tautan pelacakan ringan untuk pelanggan, dan layanan backend, dengan printer termal Bluetooth untuk tiket dan label.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Peran dan hak akses](#peran-dan-hak-akses)
- [Fitur](#fitur)
- [Manfaat](#manfaat)
- [Referensi desain](#referensi-desain)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Model data](#model-data)
- [Alur utama](#alur-utama)
- [Keamanan dan keandalan](#keamanan-dan-keandalan)
- [Pengujian](#pengujian)
- [Fase pengembangan](#fase-pengembangan)
- [Penyesuaian](#penyesuaian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Cucian tertukar atau tercampur karena tiket ditulis tangan. Pelanggan bertanya "sudah selesai belum?" lewat chat sepanjang hari. Pesanan ekspres tersendat di antara pesanan biasa, kurir mengantar tanpa urutan, dan klaim pakaian rusak berakhir adu argumen tanpa bukti kondisi awal.

Melacak setiap item dengan barcode mengurangi tertukar dan klaim. Pelanggan yang bisa melihat statusnya sendiri berhenti bertanya. Kasir tetap bekerja saat internet putus karena aplikasi menyimpan data di perangkat.

## Peran dan hak akses

Satu pemesan per instalasi, bukan multi-tenant. Peran adalah kontrol akses di dalam satu laundry dan ditegakkan di server. Menyembunyikan menu di aplikasi bukan kontrol akses.

| Peran | Siapa | Boleh | Tidak boleh |
| --- | --- | --- | --- |
| **Pemilik** | Pemilik laundry | Semuanya: layanan dan tarif, paket, deposit, keputusan klaim sampai dan melebihi batas, persetujuan tutup kas, laporan, pengguna dan perangkat, pengaturan, cadangan | Menghapus log audit |
| **Kasir** | Staf di konter | Menerima pesanan, menimbang dan menghitung, mencetak tiket dan label, menerima pembayaran (tunai, QRIS, paket, deposit), menyerahkan cucian, mengisi deposit, mencatat klaim, membuka dan menutup lacinya sendiri | Mengubah tarif, memutuskan klaim di atas batasnya, melihat laci kasir lain, membatalkan pesanan setelah pencucian dimulai tanpa pemilik |
| **Operator** | Staf cuci, kering, dan setrika | Memindai item untuk memajukan tahap, melihat antrean kerja dan tenggat, melaporkan item bermasalah | Melihat harga, pembayaran, nomor telepon pelanggan, atau data keuangan apa pun; melewati atau memundurkan tahap tanpa alasan tertulis |
| **Kurir** | Staf jemput dan antar | Melihat daftar perhentiannya sendiri, menandai sudah dijemput atau diantar, mengambil foto dan tanda tangan serah terima, melaporkan percobaan gagal | Melihat pesanan yang tidak ditugaskan kepadanya, harga selain jumlah yang harus ditagih, atau perhentian kurir lain |
| **Pelanggan** (tanpa login) | Siapa pun yang punya tautan pelacakan | Melihat status, estimasi, dan jendela jemput atau antar untuk pesanannya sendiri | Melihat pesanan lain, alamat lengkap, harga pelanggan lain, atau catatan internal |

Aksi sensitif (memundurkan tahap, pembatalan setelah pencucian, kompensasi klaim, penyesuaian deposit, diskon, penghapusan selisih laci) memerlukan PIN pemilik atau alasan tertulis dan selalu masuk log audit: siapa, apa, mengapa, dan kapan.

## Fitur

**Penerimaan dan tiket**
- Pesanan kiloan (dibulatkan ke 0,5 kg atau menurut aturan), satuan (jas, selimut, sepatu), atau campuran dalam satu tiket.
- Label barcode per item atau per kantong; item satuan mencatat kondisi awal dan foto noda atau cacat, dan pengakuan pelanggan atas kondisi itu dicatat saat penerimaan.
- Prioritas ekspres dan kilat dengan tarif dan tenggat berbeda; pesanan ekspres naik otomatis di antrean kerja.
- Tiket termal dengan nomor, estimasi selesai, dan tautan pelacakan; cetak ulang dicatat sebagai salinan.
- Penerimaan berjalan offline; nomor tiket dibuat per perangkat (misalnya `CK-A2-20261209-0015`) agar tidak bentrok saat sinkron.
- Data pelanggan dengan nomor telepon, alamat opsional, dan catatan seperti "tanpa kanji"; pelanggan lama ditemukan lewat nomor telepon.
- Pesanan bisa diubah sebelum pencucian dimulai (berat, item, layanan) dengan perubahan tercatat; setelah itu hanya pemilik yang boleh mengubah.

**Tahap pengerjaan**
- Tahap: diterima, cuci, kering, setrika, siap; sebagian layanan melewati tahap (cuci dan kering tanpa setrika).
- Operator memindai barcode untuk memajukan tahap; tahap tidak bisa dilewati atau dimundurkan tanpa alasan tertulis.
- Memindai item yang tidak ada di tiket ditolak; jumlah item pada tahap "siap" harus sama dengan saat diterima, dan selisih memunculkan peringatan.
- Antrean kerja diurutkan menurut tenggat; item yang lewat tenggat ditandai merah.
- Dua operator yang memindai item yang sama bersamaan tidak bisa sama-sama memajukannya: tahap hanya maju ke depan dan pemindaian kedua diberi tahu bahwa tahap itu sudah selesai.
- Item bermasalah (warna luntur, kancing hilang, noda yang tidak hilang) ditandai dengan foto pada tahap tempat ditemukan dan bisa membuka klaim atau catatan untuk pelanggan.

**Harga, paket, dan deposit**
- Tarif per kilo, per item, dan tambahan (pelembut khusus, noda berat); tarif minimum per pesanan.
- Paket langganan (misalnya 20 kg sebulan) dengan masa berlaku; kuota tidak menumpuk, dan sisa dipotong dari pesanan berikutnya. Pesanan yang lebih besar dari sisa kuota memakai kuota lalu sisanya ditagih dengan tarif normal.
- Deposit prabayar: saldo berkurang saat pesanan diambil; tidak bisa negatif dan setiap isi ulang dicatat per pembayaran. Pengembalian deposit hanya boleh oleh pemilik dengan alasan.
- Pembayaran tunai, QRIS, atau saldo; dilunasi saat pengambilan atau di muka; pesanan yang baru sebagian dibayar menampilkan sisa tagihan.
- Uang disimpan sebagai rupiah bilangan bulat, dan kebijakan pembulatan diatur serta tampil di tiket.

**Jemput, antar, dan rute**
- Permintaan jemput dengan jendela waktu dan alamat; zona dengan ongkos antar berbeda.
- Pengelompokan per zona dan urutan rute yang efisien; kurir melihat daftar perhentian di aplikasi dan dapat mengurutkan ulang.
- Jemput atau antar yang gagal (tidak ada orang): telepon, jadwalkan ulang sekali, lalu kembali ke toko dengan biaya tercatat.
- Bukti serah terima berupa foto dan tanda tangan; bekerja offline lalu sinkron.
- Bayar di tempat dicatat atas nama kurir dan diselesaikan di akhir hari; selisih tampil saat kurir menutup hari.

**Klaim dan pengambilan**
- Klaim kerusakan atau kehilangan terkait item, foto kondisi awal, dan riwayat tahap; keputusan kompensasi punya batas nominal yang dikonfigurasi, dan di atasnya hanya pemilik yang memutuskan.
- Barang diserahkan hanya bila tiket atau barcode cocok; pengambilan oleh orang lain memerlukan kode.
- Cucian yang tidak diambil melewati batas hari ditandai dan diingatkan; kebijakan penyimpanan diatur pemilik.
- Klaim bisa diselesaikan sebagai potongan pesanan berikutnya, kredit deposit, atau tunai, dan setiap penyelesaian dicatat.

**Pelacakan pelanggan**
- Tautan dengan token acak panjang menampilkan lini masa status (diterima, dicuci, dikeringkan, disetrika, siap, dalam perjalanan, diantar), estimasi, dan jendela jemput atau antar; tidak menampilkan harga pesanan lain maupun alamat lengkap.
- Pesan "siap" bisa dikirim lewat tautan WhatsApp yang disusun kasir; tidak ada yang terkirim otomatis kecuali pemilik mengaktifkan adaptornya.

**Laporan**
- Pendapatan harian, kas laci, piutang, pemakaian paket dan deposit, produktivitas per operator, jumlah klaim, dan rata-rata waktu per tahap.
- Tutup kas harian membandingkan kas di sistem dengan hitungan fisik; selisih dicatat atas nama kasir.

**Administrasi**
- Pendaftaran perangkat dengan pencabutan; data lokal di perangkat dienkripsi dan dihapus saat dicabut.
- Cadangan harian dengan retensi, dan pemulihan yang terdokumentasi.
- Log audit yang hanya bisa ditambah, bisa disaring menurut pengguna, aksi, dan tanggal.

**Peran dalam satu usaha:** pemilik, kasir, operator, dan kurir. Operator tidak melihat harga maupun data keuangan.

## Manfaat

**Untuk pemilik:** cucian tidak tertukar, klaim punya bukti, pesanan ekspres tidak tersendat, dan kas harian cocok.

**Untuk pelanggan:** status terlihat tanpa bertanya, estimasi jelas, dan jemput serta antar terjadwal.

## Referensi desain

Mengikuti `../../refrensi-design/web/dashboard/dashboard-fleetyu-logistics.png`. Isi gambar: sidebar hijau tua dengan menu berkelompok (Logistics, Orders, Inventory, Fleet) di atas latar konten abu-abu kehijauan terang; kartu putih membulat dengan judul dan filter kecil; kartu "Delivery Vehicle" yang mendaftar kendaraan dengan lencana status dan ETA; kartu "Tracking Delivery" dengan peta dan lini masa titik status (Checking, In Transit, Delivered); kartu kapasitas berupa batang horizontal per hari; serta tabel pembayaran dengan lencana Paid, Pending, dan Unpaid. Yang dipinjam: lini masa status untuk halaman pelacakan pelanggan, daftar kurir dengan lencana status, kartu kapasitas untuk beban antrean per tahap, dan palet hijau-teal. Aplikasi Android kasir meringkas gaya ini menjadi satu kartu per layar.

## Arsitektur

```mermaid
flowchart LR
    A["Android kasir<br/>Compose + Room"] -- "sinkron" --> B["API Ktor"] --> C[("PostgreSQL")]
    A -- "Bluetooth" --> D["Printer termal"]
    B --> E["Adaptor QRIS, WhatsApp"]
    B --> F["Halaman pelacakan (tautan)"]
    G["Android kurir"] -- "sinkron" --> B
```

## Tech stack

Kasir berdiri di konter dengan tablet atau ponsel Android murah, printer termal Bluetooth, dan internet toko yang sering putus. Pelanggan hanya sesekali membuka tautan.

| Lapisan | Teknologi | Alasan |
| --- | --- | --- |
| Aplikasi kasir dan operator | Kotlin dengan Jetpack Compose (Android native) | Akses langsung ke kamera pemindai barcode dan printer Bluetooth; performa baik di perangkat murah. |
| Penyimpanan lokal | Room (SQLite) | Kasir bekerja penuh offline; sinkron saat sinyal kembali. |
| Printer | ESC/POS lewat Bluetooth | Standar untuk printer tiket dan label termal murah. |
| Sinkron dan backend | Ktor (Kotlin) | Satu bahasa dengan aplikasi; model data bisa dipakai bersama. |
| Database | PostgreSQL, satu database per pemesan | Transaksi untuk saldo deposit dan kuota paket. Bukan multi-tenant. |
| Halaman pelacakan | Halaman statis ringan yang disajikan Ktor | Terbuka cepat dari tautan WhatsApp di jaringan lambat, tanpa instalasi. |
| Tugas terjadwal | Penjadwal di Ktor dengan antrean di PostgreSQL | Pengingat pengambilan dan tutup kas. |
| Integrasi | QRIS dan WhatsApp lewat adaptor | Bisa dimatikan lewat konfigurasi. |

## Model data

Customer, Order, OrderItem, Barcode, WorkStage, StageHistory, Service, Rate, Package, PackageUsage, Deposit, DepositEntry, Payment, Pickup, Delivery, HandoverProof, Claim, ConditionPhoto, CashClose, User, Device, SyncOperation, AuditLog.

## Alur utama

- **Pesanan:** `diterima`, `dicuci`, `dikeringkan`, `disetrika`, `siap`, `diantar atau diambil`, `selesai`. Cabang: `dibatalkan` sebelum pencucian, `item bermasalah` (klaim), `antar gagal` (dijadwalkan ulang atau kembali ke toko), `tidak diambil`.
- **Jemput:** `dijadwalkan`, `dijemput`, `diterima di toko`; percobaan gagal dijadwalkan ulang sekali, lalu dikembalikan.
- **Paket dan deposit:** kuota dan saldo dipotong dalam satu transaksi saat pesanan diambil; permintaan yang diulang tidak bisa memotong dua kali.
- **Klaim:** `dicatat`, `ditinjau`, `diputuskan` (dalam batas atau oleh pemilik), `diselesaikan`.
- **Sinkron:** `antre`, `terkirim`, `diakui`; unggahan ganda diabaikan berdasarkan idempotency key, dan tahap hanya maju ke depan.
- **Laci kas:** `buka`, `menutup` (hitung buta), `tutup` dengan selisih.

Setiap perubahan tahap mencatat operator dan waktu di log audit.

## Keamanan dan keandalan

- Hak akses per peran diperiksa di server, termasuk menyembunyikan harga dari operator dan kurir.
- Tautan pelacakan memakai token acak panjang dan hanya menampilkan status, bukan alamat lengkap.
- Callback pembayaran diverifikasi dan idempoten; isi ulang deposit tidak bisa dihitung dua kali.
- Sinkron memakai idempotency key per operasi; konflik mengikuti aturan jelas (tahap hanya maju).
- Data lokal di perangkat dienkripsi, dan perangkat yang dicabut dihapus datanya pada kontak berikutnya.
- Layanan pihak ketiga (QRIS, WhatsApp) hanya diakses lewat adaptor yang bisa dimatikan.
- Cadangan PostgreSQL harian terenkripsi dengan uji pemulihan.

## Pengujian

- Tes unit untuk pembulatan kilo, tarif, kuota paket (termasuk pesanan yang lebih besar dari kuota), dan saldo deposit.
- Uji konkurensi untuk dua perangkat yang memajukan item yang sama dan pemotongan saldo bersamaan.
- Sinkron offline dengan nomor tiket dari dua perangkat.
- Uji perangkat untuk printer termal (putus di tengah tiket) dan pemindai barcode (cahaya redup).
- Alur dari penerimaan sampai pengambilan, antar gagal, dan klaim.
- Uji hak akses untuk setiap peran terhadap setiap endpoint sensitif, termasuk bahwa operator tidak pernah menerima harga.
- Uji halaman pelacakan bahwa sebuah token hanya mengungkap pesanannya sendiri.

## Fase pengembangan

1. Penerimaan, tiket barcode, dan pembayaran dasar (offline-first).
2. Tahap kerja, antrean, dan halaman pelacakan.
3. Paket, deposit, ekspres, serta jemput dan antar dengan rute.
4. Klaim kerusakan, tutup kas, dan laporan.

## Penyesuaian

Nama usaha, logo, warna, layanan dan tarif, aturan pembulatan, tarif ekspres, zona antar, batas klaim, batas hari penyimpanan, dan format tiket, lewat konfigurasi. Satu pemesan per instalasi, bukan multi-tenant; usaha dengan beberapa gerai adalah pertanyaan terbuka untuk pemilik.

## Status

Kerangka proyek sudah terpasang: backend Ktor (`backend/`) dengan endpoint health dan tes awal yang lulus, proyek Android (`android/`, Kotlin, Jetpack Compose) dengan layar placeholder, halaman pelacakan placeholder (`tracking/`), dan CI. **Aplikasi Android belum dibangun dan belum diuji di mesin penulis karena Android SDK tidak terpasang di sana;** job CI yang membangunnya. Fitur belum diimplementasikan.

## Memulai

### Prasyarat

- JDK 17+ (backend)
- Android SDK (aplikasi Android, tidak wajib untuk backend)
- PostgreSQL 16+ (belum dibutuhkan oleh kerangka)

### 1. Backend (API)

Sudah diuji dari salinan bersih.

```bash
cd backend
./gradlew test             # mengunduh Gradle 9.5 dan dependensi pada jalan pertama
./gradlew run              # http://127.0.0.1:8080  (cek kesehatan: /health)
```

Pengaturan berasal dari variabel lingkungan yang tercantum di `backend/.env.example`; jangan commit nilai nyata.

### 2. Aplikasi Android

Belum dibangun dan belum diuji di mesin ini (tanpa Android SDK). Dengan SDK terpasang:

```bash
cd android
./gradlew assembleDebug
```

### Penerapan

Bangun backend dengan `./gradlew installDist` dan jalankan di belakang Nginx dengan database PostgreSQL; halaman pelacakan adalah berkas statis di `tracking/public/`. Kontainerisasi dibuat manual di VPS dan bukan bagian repositori ini.

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
