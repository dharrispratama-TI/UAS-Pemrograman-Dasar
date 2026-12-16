# KantinKu — Aplikasi Console Kasir Kantin (TypeScript)

Aplikasi console berbasis **TypeScript** untuk pengelolaan menu dan transaksi kasir kantin (**CRUD + Search + Kasir Transaksi**), disusun sebagai Proyek Ujian Akhir Semester (UAS) Mata Kuliah **Pemrograman Dasar**.

**Program Studi Teknologi Informasi — Fakultas Vokasi — Universitas Brawijaya (2026)**
**Dosen Pengampu:** Salnan Ratih Asriningtias, ST., MT.

**Kelas / Kelompok:** T1G / Kelompok 08
**Repository (Public):** https://github.com/dharrispratama-TI/UAS-Pemrograman-Dasar

## Tim Penyusun dan Tabel Kontribusi

| No | Nama Lengkap | NIM | Akun GitHub | Fitur / Bagian yang Dikerjakan | Pull Request Utama |
|----|--------------|-----|-------------|--------------------------------|--------------------|
| 1 | Cristian Lambok Marshel Rajagukguk | 263140707111077 | [@cristianlambok](https://github.com/cristianlambok) | Setup Repo, Struktur Data, Menu Utama, Create, Kasir, & Dokumentasi | Belum ada |
| 2 | Bagas Febriato | 263140707111078 | [@bagasvscode-svg](https://github.com/bagasvscode-svg) | Fitur Read, Update, & Flowchart | Belum ada |
| 3 | Danial Rajwa Harris Pratama | 263140707111057 | [@dharrispratama-TI](https://github.com/dharrispratama-TI) | Delete, Search, README, & penyusunan laporan | [PR #1](https://github.com/cristianlambok/UAS-Pemrograman-Dasar/pull/1) (belum digabung) |

## Fitur Aplikasi

1. **Menu Utama (`mainMenu`)** — Navigasi berulang (`while` + `switch-case`) dengan penanganan input menu tidak valid.
2. **Create (`tambahMenu`)** — Menambahkan item menu kantin baru dengan validasi ID unik, kategori, harga, stok, dan status ketersediaan.
3. **Read (`tampilkanDataMenu`)** — Menampilkan seluruh daftar menu dalam tabel terminal, ringkasan inventaris (total stok, rata-rata harga, total nilai aset), serta detail item berdasarkan ID.
4. **Update (`ubahDataMenu`)** — Memperbarui data menu berdasarkan ID menggunakan `findIndex()`. Nilai lama ditampilkan dulu, dan kolom yang tidak ingin diubah cukup dilewati dengan Enter.
5. **Delete (`hapusDataMenu`)** — Menghapus menu berdasarkan ID dengan konfirmasi `Y/N` menggunakan `splice()`.
6. **Search (`cariMenu`)** — Pencarian kata kunci (nama/ID) dan filter tambahan (kategori, batas harga maksimal, dan status tersedia) dengan *nested if* 3 tingkat.
7. **Transaksi Kasir (`prosesTransaksiKasir`)** — Simulasi pemesanan pelanggan, pemotongan stok otomatis, perhitungan diskon promo, dan pencetakan struk pembayaran.

## Cara Instal dan Menjalankan

Butuh [Node.js](https://nodejs.org) versi 18 ke atas.

```bash
# 1. Install dependencies
npm install

# 2. Jalankan aplikasi
npx ts-node src/index.ts
```

Data disimpan di memori, jadi kembali ke 5 data awal setiap kali program dijalankan ulang.

## Screenshot

| Fitur | Gambar |
|---|---|
| Menu utama dan input tidak valid | ![Menu utama](docs/screenshots/screenshot_1_menu_utama.png) |
| Create | ![Create](docs/screenshots/screenshot_2_create.png) |
| Read | ![Read](docs/screenshots/screenshot_3_read.png) |
| Update | ![Update](docs/screenshots/screenshot_4_update.png) |
| Delete | ![Delete](docs/screenshots/screenshot_5_delete.png) |
| Search | ![Search](docs/screenshots/screenshot_6_search.png) |

## Struktur Direktori

```text
.
├── docs/
│   ├── LAPORAN_UAS.md               # Laporan Bab I–III versi Markdown
│   ├── UAS_T1G_Kelompok-08.docx     # Laporan UAS
│   ├── flowchart_menu_utama.png     # Flowchart alur menu utama (Bab II)
│   └── screenshots/                 # Screenshot hasil pengujian
├── src/
│   └── index.ts                     # Seluruh kode aplikasi
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md
```
