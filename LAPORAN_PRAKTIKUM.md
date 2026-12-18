# Laporan Praktikum / Tugas Pemrograman Web 4

## Halaman Sampul (Cover)

<div align="center">

# DASHBOARD MANAGEMENT ASET

### Sistem Pengelolaan dan Monitoring Aset Inventaris Kantor

**Mata Kuliah:** Workshop Pemrograman Web 4  
**Semester:** 5  
**Tahun Akademik:** 2026/2027  
**Tanggal Pengumpulan:** 18 Desember 2026

---

### Identitas Mahasiswa / Kelompok

| Keterangan | Isian |
|---|---|
| Nama | [Isi nama mahasiswa] |
| NIM | [Isi NIM] |
| Kelas / Kelompok | [Isi kelas atau kelompok] |
| Dosen Pengampu | [Isi nama dosen pengampu] |

</div>

---

## Ringkasan Ruang Lingkup Aplikasi

Dashboard Management Aset adalah aplikasi web berbasis React yang digunakan untuk memantau inventaris aset kantor. Aplikasi menampilkan ringkasan jumlah barang, total unit fisik, total nilai aset, dan jumlah kategori. Pengguna dapat mencari barang berdasarkan nama atau kode, menyaring data berdasarkan kategori atau kode barang, mereset filter, serta menyembunyikan atau menampilkan kolom detail.

Data yang digunakan merupakan data aset contoh yang disimpan di dalam aplikasi. Aplikasi ini mencakup 15 jenis barang pada tiga kategori, yaitu Komputer, Alat Tulis Kantor (ATK), dan Furniture.

---

# BAB I — Pendahuluan

## 1.1 Latar Belakang

Pengelolaan aset kantor membutuhkan pencatatan yang rapi agar informasi jumlah barang, nilai aset, dan kategori dapat dibaca dengan cepat. Jika data inventaris hanya disimpan dalam daftar biasa, pengguna akan kesulitan menemukan barang tertentu, membandingkan nilai aset, atau mendapatkan ringkasan keseluruhan.

Dashboard Management Aset dibuat sebagai solusi antarmuka untuk menampilkan data inventaris secara terstruktur. Aplikasi menggunakan pencarian dan filter sehingga pengguna dapat mempersempit data yang ditampilkan. Selain itu, dashboard menyajikan statistik ringkas untuk membantu pengguna memahami kondisi inventaris tanpa membaca seluruh tabel.

## 1.2 Tujuan Tugas

Tujuan dari pembuatan aplikasi ini adalah:

1. Menerapkan komponen React untuk membangun antarmuka dashboard.
2. Menggunakan `useState` untuk mengelola pencarian, filter, dan tampilan detail.
3. Menggunakan `useRef` untuk mengontrol fokus pada kolom pencarian.
4. Mengolah data array dengan `filter`, `reduce`, `map`, dan `Set`.
5. Mengirim data dan fungsi melalui props antar-komponen.
6. Menampilkan data keuangan dalam format mata uang Rupiah.
7. Membuat antarmuka responsif dengan React dan CSS.

## 1.3 Batasan Masalah

Ruang lingkup aplikasi dibatasi sebagai berikut:

- Aplikasi hanya menampilkan data inventaris contoh yang disimpan secara lokal dalam `App.jsx`.
- Aplikasi belum menggunakan database atau API backend.
- Tidak tersedia fitur login, hak akses pengguna, dan pengelolaan pengguna.
- Tidak tersedia fitur tambah, ubah, atau hapus aset.
- Pencarian dilakukan berdasarkan nama barang atau kode barang.
- Filter tersedia berdasarkan kode barang dan kategori.
- Nilai aset dihitung dari `jumlah × hargaSatuan`.
- Data tidak disimpan secara permanen setelah halaman dimuat ulang.

---

# BAB II — Landasan Teori & Arsitektur Sistem

## 2.1 Teknologi yang Digunakan

| Teknologi | Versi / Keterangan |
|---|---|
| React | `^19.3.1` |
| React DOM | `^19.3.1` |
| Vite | `^8.4.0` |
| Plugin React untuk Vite | `^6.3.0` |
| ESLint | `^10.15.0` |
| JavaScript | ECMAScript Modules (`type: module`) |
| CSS | CSS kustom untuk tata letak dan responsivitas |
| Node.js | Versi yang mendukung Vite 8; gunakan `node --version` untuk mencatat versi aktual |
| Package Manager | npm |

### 2.1.1 Penjelasan Singkat Teknologi

- **React** digunakan untuk membangun antarmuka berbasis komponen.
- **Vite** berfungsi sebagai development server dan build tool yang cepat.
- **React DOM** digunakan untuk menampilkan komponen React ke elemen HTML dengan ID `root`.
- **ESLint** digunakan untuk memeriksa kualitas dan konsistensi kode JavaScript.
- **CSS** digunakan untuk mengatur tampilan dashboard, tabel, kartu statistik, filter, dan responsivitas.

## 2.2 Arsitektur Sistem

Aplikasi menggunakan arsitektur komponen frontend tanpa backend:

```text
Browser
  ↓
main.jsx
  ↓
App.jsx
  ├── Header.jsx
  ├── Statistik.jsx
  └── DaftarBarang.jsx
```

## 2.3 Alur Kerja Aplikasi

1. `main.jsx` mengambil elemen `#root` dari `index.html`.
2. `main.jsx` merender komponen `App` di dalam `StrictMode`.
3. `App.jsx` menyimpan data barang dan state pencarian/filter.
4. `App.jsx` memfilter data berdasarkan kata kunci, kategori, dan kode barang.
5. `App.jsx` menghitung statistik keseluruhan dan subtotal hasil filter.
6. `Header` menampilkan judul aplikasi.
7. `Statistik` menerima nilai statistik melalui props dan menampilkannya dalam kartu.
8. `DaftarBarang` menerima data hasil filter dan menampilkan tabel barang.
9. Tombol reset mengosongkan state filter dan mengembalikan fokus ke pencarian.
10. Tombol detail mengubah state `tampilkanDetail` untuk menyembunyikan atau menampilkan kolom jumlah dan harga.

---

# BAB III — Perancangan & Implementasi

## 3.1 Struktur Folder dan File

```text
ManagementAsset/
├── public/
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── assets/
│   │   ├── hero.png
│   │   ├── react.svg
│   │   └── vite.svg
│   ├── components/
│   │   ├── DaftarBarang.jsx
│   │   ├── Header.jsx
│   │   └── Statistik.jsx
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── eslint.config.js
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

### Fungsi File Utama

| File | Fungsi |
|---|---|
| `index.html` | Dokumen HTML utama yang menyediakan elemen `div#root`. |
| `src/main.jsx` | Entry point React dan tempat aplikasi dipasang ke DOM. |
| `src/App.jsx` | Menyimpan data aset, state, logika filter, perhitungan statistik, dan susunan utama dashboard. |
| `src/components/Header.jsx` | Menampilkan judul dan deskripsi aplikasi. |
| `src/components/Statistik.jsx` | Menampilkan kartu total barang, total nilai, dan kategori. |
| `src/components/DaftarBarang.jsx` | Menampilkan tabel hasil filter beserta kondisi data kosong. |
| `src/App.css` | Mengatur tata letak dan desain komponen dashboard. |
| `src/index.css` | Mengatur style global dan dasar halaman. |
| `vite.config.js` | Mengatur plugin React dan base path `/ManagementAsset/`. |
| `eslint.config.js` | Mengatur aturan pemeriksaan kode ESLint. |
| `package.json` | Mendefinisikan dependency dan script menjalankan aplikasi. |

## 3.2 Potongan Kode Inti

### 3.2.1 State dan Filter Data

```jsx
const [keyword, setKeyword] = useState("");
const [kategori, setKategori] = useState("Semua");
const [kodeBarang, setKodeBarang] = useState("Semua");

const barangFiltered = dataBarang.filter((b) => {
  const cocokKeyword =
    b.nama.toLowerCase().includes(keyword.toLowerCase()) ||
    b.kode.toLowerCase().includes(keyword.toLowerCase());

  const cocokKategori =
    kategori === "Semua" || b.kategori === kategori;

  const cocokKode =
    kodeBarang === "Semua" || b.kode.startsWith(kodeBarang);

  return cocokKeyword && cocokKategori && cocokKode;
});
```

**Penjelasan:** `keyword`, `kategori`, dan `kodeBarang` disimpan sebagai state. Setiap perubahan input memicu proses `filter` untuk menghasilkan array barang yang sesuai dengan seluruh kriteria aktif.

### 3.2.2 Perhitungan Statistik

```jsx
const totalItem = dataBarang.length;

const totalUnit = dataBarang.reduce(
  (total, b) => total + b.jumlah,
  0
);

const totalNilai = dataBarang.reduce(
  (total, b) => total + b.jumlah * b.hargaSatuan,
  0
);

const totalKategori = new Set(
  dataBarang.map((b) => b.kategori)
).size;
```

**Penjelasan:** `reduce` digunakan untuk menjumlahkan unit dan nilai aset. `map` mengambil kategori dari setiap barang, sedangkan `Set` menghapus duplikasi kategori sehingga jumlah kategori unik dapat dihitung.

### 3.2.3 Pengiriman Props ke Komponen

```jsx
<Statistik
  totalItem={totalItem}
  totalUnit={totalUnit}
  totalNilai={totalNilai}
  totalKategori={totalKategori}
/>

<DaftarBarang
  barang={barangFiltered}
  tampilkanDetail={tampilkanDetail}
/>
```

**Penjelasan:** Komponen `Statistik` dan `DaftarBarang` menerima data dari `App` melalui props. Pendekatan ini menjaga `App` sebagai pengelola state utama sementara komponen tampilan menjadi lebih terpisah dan mudah digunakan kembali.

### 3.2.4 Reset Filter dan Fokus Pencarian

```jsx
const searchRef = useRef(null);

const handleResetSearch = () => {
  setKeyword("");
  setKategori("Semua");
  setKodeBarang("Semua");

  if (searchRef.current) {
    searchRef.current.focus();
  }
};
```

**Penjelasan:** `useRef` menyimpan referensi ke input pencarian. Setelah filter direset, input tersebut kembali difokuskan agar pengguna dapat langsung melakukan pencarian baru.

### 3.2.5 Format Rupiah

```jsx
const formatRupiah = (angka) => {
  return new Intl.NumberFormat("id-ID", {
    style: "currency",
    currency: "IDR",
    maximumFractionDigits: 0,
  }).format(angka);
};
```

**Penjelasan:** `Intl.NumberFormat` mengubah angka menjadi format mata uang Indonesia, misalnya `Rp 16.499.000`.

## 3.3 Hasil Perhitungan Data

Berdasarkan 15 data aset yang tersedia:

| Ringkasan | Nilai |
|---|---:|
| Total jenis barang | 15 item |
| Total unit fisik | 154 unit |
| Total kategori | 3 kategori |
| Total nilai aset | Rp 528.038.000 |

Nilai tersebut diperoleh dari penjumlahan `jumlah × hargaSatuan` pada seluruh barang.

## 3.4 Screenshot Aplikasi

> **Petunjuk:** Jalankan aplikasi dengan `npm run dev`, buka alamat yang ditampilkan Vite, lalu ambil screenshot. Ganti area placeholder berikut dengan gambar hasil tangkapan layar.

### 3.4.1 Tampilan Dashboard Utama

```text
[Sisipkan screenshot dashboard utama di sini]
```

**Keterangan:** Menampilkan header, kartu statistik, form pencarian/filter, dan tabel daftar aset.

### 3.4.2 Hasil Pencarian atau Filter

```text
[Sisipkan screenshot hasil pencarian/filter di sini]
```

**Keterangan:** Menampilkan data yang tersaring serta subtotal nilai filter.

### 3.4.3 Tampilan Data Kosong

```text
[Sisipkan screenshot tampilan data kosong di sini]
```

**Keterangan:** Menampilkan pesan ketika pencarian atau filter tidak menghasilkan data.

### 3.4.4 Tampilan Responsif

```text
[Sisipkan screenshot tampilan mobile/responsif di sini]
```

**Keterangan:** Menampilkan tampilan aplikasi pada ukuran layar yang lebih kecil.

## 3.5 Cara Menjalankan Aplikasi

1. Pastikan Node.js dan npm telah terpasang.
2. Buka terminal pada folder proyek.
3. Jalankan perintah instalasi dependency:

   ```bash
   npm install
   ```

4. Jalankan development server:

   ```bash
   npm run dev
   ```

5. Buka alamat lokal yang ditampilkan oleh Vite pada browser.

Untuk membuat versi produksi:

```bash
npm run build
```

Untuk memeriksa kode dengan ESLint:

```bash
npm run lint
```

## 3.6 Pengujian Fungsional

| No. | Skenario Pengujian | Langkah Pengujian | Hasil yang Diharapkan |
|---|---|---|---|
| 1 | Menampilkan dashboard | Buka aplikasi | Header, tiga kartu statistik, filter, dan tabel tampil |
| 2 | Pencarian nama | Ketik nama barang | Tabel hanya menampilkan barang yang namanya cocok |
| 3 | Pencarian kode | Ketik kode seperti `KMP` | Tabel menampilkan barang dengan kode yang sesuai |
| 4 | Filter kategori | Pilih `Furniture` | Tabel menampilkan barang kategori Furniture |
| 5 | Filter kode | Pilih `Kode ATK` | Tabel menampilkan barang dengan kode diawali `ATK` |
| 6 | Gabungan filter | Gunakan pencarian dan filter bersamaan | Hasil memenuhi seluruh kriteria aktif |
| 7 | Reset filter | Tekan tombol `Reset` | Semua filter kembali ke kondisi awal |
| 8 | Sembunyikan detail | Tekan tombol detail | Kolom jumlah, harga satuan, dan total nilai disembunyikan |
| 9 | Data tidak ditemukan | Masukkan kata kunci acak | Muncul pesan “Tidak Ada Data Barang” |
| 10 | Format mata uang | Periksa nilai harga | Harga ditampilkan dalam format Rupiah |

---

# BAB IV — Penutup & Lampiran

## 4.1 Kesimpulan

Dashboard Management Aset telah dibangun dengan React dan Vite sebagai aplikasi frontend untuk menampilkan dan memantau data inventaris kantor. Aplikasi mampu menampilkan ringkasan aset, melakukan pencarian berdasarkan nama atau kode barang, menyaring berdasarkan kategori dan kode, mereset filter, serta menyembunyikan atau menampilkan detail tabel.

Implementasi telah menggunakan state React, referensi DOM, props antar-komponen, dan fungsi pengolahan array. Dengan data contoh yang tersedia, aplikasi menghasilkan 15 jenis barang, 154 unit fisik, 3 kategori, dan total nilai aset sebesar Rp 528.038.000.

Secara umum, tujuan tugas telah tercapai pada lingkup frontend. Aplikasi belum mencakup penyimpanan database, koneksi API, autentikasi, dan fitur CRUD karena berada di luar batasan masalah yang ditentukan.

## 4.2 Saran Pengembangan

Pengembangan berikutnya dapat mencakup:

- Penyimpanan data menggunakan database dan API.
- Fitur tambah, ubah, dan hapus aset.
- Autentikasi pengguna serta pembagian hak akses.
- Export laporan ke PDF atau Excel.
- Pagination untuk data yang berjumlah besar.
- Pengujian otomatis menggunakan Vitest atau React Testing Library.
- Penyimpanan filter pada URL atau local storage.

## 4.3 Lampiran

### Lampiran A — Tautan Repositori

```text
[Isi tautan GitHub/GitLab repository]
```

### Lampiran B — Perintah Pengujian

```bash
npm install
npm run dev
npm run build
npm run lint
```

### Lampiran C — Identitas Pengumpulan

| Keterangan | Isian |
|---|---|
| Nama Mahasiswa | [Isi nama] |
| NIM | [Isi NIM] |
| Kelas | [Isi kelas] |
| Dosen Pengampu | [Isi nama dosen] |
| Tanggal Pengumpulan | 18 Desember 2026 |

---

**Catatan:** Bagian dalam tanda `[Isi ...]` dan area placeholder screenshot wajib diganti sebelum laporan dicetak atau dikumpulkan.
