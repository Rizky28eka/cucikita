# AGENTS.md: Cucikita

Ikuti aturan di `../../AGENTS.md`. Berkas ini hanya memuat yang khusus untuk produk ini dan tidak boleh bertentangan dengan aturan root.

## Model

Satu pemesan per instalasi, bukan multi-tenant. Penyesuaian oleh pemesan lewat konfigurasi (nama, logo, warna, isi).

## Aturan khusus produk

- Operator dan kurir tidak boleh menerima harga atau data keuangan dari server; hak akses diperiksa di server, bukan disembunyikan di aplikasi.
- Uang disimpan sebagai rupiah bilangan bulat, tidak pernah floating point. Pemotongan kuota paket dan saldo deposit dalam satu transaksi dan idempoten.
- Satu pemesan per instalasi: usaha dengan beberapa gerai adalah pertanyaan terbuka, bukan alasan menambah multi-tenant.
- Aplikasi Android belum dibangun di mesin tanpa Android SDK; jangan menyatakannya sudah dibangun atau diuji sebelum `./gradlew assembleDebug` berhasil dijalankan.

## Pertanyaan terbuka

(Kosong. Tulis di sini bila ada keputusan produk atau keamanan yang tidak bisa dipastikan.)
