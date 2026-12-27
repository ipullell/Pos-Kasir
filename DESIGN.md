# DESIGN.md: POS dan Stok N_A THRIFT

Panduan desain untuk semua layar. Struktur mengikuti format awesome-design-md, dengan referensi gaya Airbnb yang disesuaikan untuk aplikasi kasir. Aturan bisnis mengikuti dokumen Fase 2 v.2.

## 1. Tema dan suasana
- Toko: **N_A THRIFT**, Pasar Minggu Seberang Warung serabi
- Logo: ikon Lucide `shirt` + tulisan "N_A THRIFT"
- Suasana: hangat, bersih, rapi. Ini alat kerja toko, bukan halaman promosi.
- Kepadatan: kasir padat dan cepat; admin lega dan mudah dibaca.
- Prinsip: sebagian besar layar putih dan teks gelap; pink dipakai hemat, hanya untuk hal yang bisa ditekan atau sedang dipilih.
- Bahasa: Indonesia sehari-hari.

## 2. Warna
| Token | Kode | Kegunaan |
|---|---|---|
| canvas | #FFF8FA | Latar halaman |
| surface | #FFFFFF | Kartu, sheet, formulir |
| primary-soft | #F9A8D4 | Header dan aksen lembut (teks gelap) |
| primary-tint | #FCE7F3 | Latar pilihan terpilih |
| primary | #BE185D | Tombol utama, tautan, bingkai terpilih |
| primary-pressed | #9D174D | Tombol saat ditekan |
| text | #2B1B22 | Teks utama |
| text-muted | #7A5A66 | Teks pendukung |
| border | #EBDDE2 | Garis dan bingkai |
| success | #15803D | Berhasil |
| warning | #B45309 | Stok menipis |
| danger | #B91C1C | Habis, batal, rusak/hilang |

- Teks di atas primary selalu putih; di atas primary-soft selalu gelap.
- Status selalu disertai tulisan, bukan warna saja.
- Tidak ada warna lain di luar tabel ini.

## 3. Tipografi
Font **Inter**. Angka uang dan stok memakai angka sama lebar (tabular numbers).

| Peran | Ukuran / tebal |
|---|---|
| Total bayar | 28 px / 700 |
| Judul halaman | 22 px / 600 |
| Judul bagian | 18 px / 600 |
| Isi dan input | 16 px / 400 |
| Label tombol dan navigasi | 16 px / 600 |
| Keterangan | 13 px / 400 |

Tulis judul dan tombol dengan huruf kapital di awal kata seperlunya, tidak semua kapital.

## 4. Komponen
| Komponen | Spesifikasi | Keadaan |
|---|---|---|
| Tombol utama | tinggi 48 px, sudut 8 px, latar primary | tekan, nonaktif, memuat |
| Tombol sekunder | bingkai border, latar putih | tekan, nonaktif |
| Tombol bahaya | latar danger | hanya untuk batal dan rusak/hilang |
| Input | tinggi 48 px, sudut 8 px | fokus (bingkai primary 2 px), salah (pesan di bawahnya) |
| Pencarian | bentuk pil, ikon `search` | kosong, terisi |
| Chip | bentuk pil | terpilih: latar primary-tint, bingkai primary |
| Kartu barang | sudut 14 px, area ikon `shirt` 1:1, nama maksimal 2 baris, kode, total stok, tanpa harga | di keranjang, menipis, habis |
| Badge | pil kecil, ikon + tulisan | Menipis, Habis, Batal |
| Bottom sheet | sudut atas 20 px | buka, tutup |
| Dialog konfirmasi | judul, akibat tindakan, dua tombol | untuk batalkan, hapus, nonaktifkan |
| Navigasi | kasir: tab; admin HP: menu lipat; admin tablet: sidebar | aktif |

Input uang memakai awalan "Rp", keyboard angka, dan pemisah ribuan.

## 5. Tata letak
- Skala jarak: 4, 8, 12, 16, 24, 32 px
- Tepi layar: 16 px (HP), 24 px (tablet)
- Jarak antarkartu: 8 px (HP), 16 px (tablet)
- Satu tombol utama per layar, diletakkan di bawah agar mudah dijangkau ibu jari.

## 6. Kedalaman
- Desain datar. Pemisahan memakai bingkai 1 px dan jarak.
- Hanya satu tingkat bayangan, untuk bottom sheet, dialog, dan menu.
- Latar di belakang dialog: hitam 50%.

## 7. Boleh dan jangan (anti AI slop)
**Boleh**
- Pakai data contoh yang masuk akal: nama barang, kode, stok, dan rupiah.
- Rata kiri untuk teks, rata kanan untuk angka di tabel.
- Pakai komponen yang sama untuk fungsi yang sama.

**Jangan**
- Gradasi, efek kaca, cahaya (glow), atau bayangan bertumpuk
- Emoji sebagai ikon, atau ikon di luar Lucide
- Hero, slogan, atau kalimat sambutan di dalam aplikasi
- Kartu di dalam kartu di dalam kartu
- Semua hal dibuat bulat besar atau diberi warna pink
- Grafik, statistik, atau fitur yang tidak ada di daftar layar
- Lorem ipsum, testimoni, atau angka karangan seperti persentase kenaikan

## 8. Responsif
| Perangkat | Lebar acuan | Kartu barang | Catatan |
|---|---|---|---|
| HP | 390 px | 3 per baris | Tabel menjadi daftar kartu |
| Tablet (admin) | 1024 px | 4 sampai 5 per baris | Sidebar tetap tampil |

Area sentuh minimal 48 x 48 px. Kasir hanya didesain untuk HP; admin untuk HP dan tablet.

## 9. Panduan untuk agen
Layar:
- **Umum:** Login (username, sandi, Lupa Sandi), Lupa Sandi admin (email, kode atau tautan).
- **Kasir:** Kasir (tab, cari nama atau kode, chip kategori, grid, tombol "Keranjang (n)"); sheet varian (warna, ukuran dengan sisa stok, jumlah); Keranjang (daftar, input Total, Tunai/QRIS, uang diterima, Uang Pas, kembalian, Selesai); Sukses (Cetak Struk, Transaksi Baru); Riwayat Hari Ini (cetak ulang, batalkan dengan alasan).
- **Dashboard:** omzet dan transaksi hari ini, stok menipis, model terlaris, ringkasan bulan ini.
- **Barang & Stok:** cari, tambah barang, tab Daftar Barang dan Riwayat Stok; kategori, kode, nama, merek, foto, modal, harga jual, varian; Tambah, Kurangi, Rusak/Hilang.
- **Riwayat Penjualan:** filter tanggal, rincian item, diskon, nama kasir, batalkan.
- **Biaya Operasional:** daftar, tambah, ubah, hapus.
- **Laporan:** pilih bulan; omzet, modal terjual, laba kotor, margin, diskon, biaya, kerugian, laba bersih; tanda bila modal kosong.
- **Konfigurasi:** akun kasir, email dan sandi admin, data toko, batas stok menipis (awal: 3).

Aturan wajib:
1. Layar kasir tidak menampilkan harga satuan maupun modal.
2. Total diisi manual dan harus lebih dari nol.
3. Jumlah tidak boleh melebihi stok.
4. Struk tanpa harga per barang.
5. Setiap daftar punya keadaan kosong, memuat, dan gagal.
6. Saat internet putus, tampilkan pesan jelas dan jangan hilangkan isi keranjang.

Cara kerja: kerjakan satu layar, berhenti, tunggu diperiksa. Jangan menambah layar atau fitur tanpa diminta.

Belum dipastikan: apakah barang thrift hanya satu buah per model. Jika ya, kartu, varian, dan formulir barang perlu disederhanakan.
