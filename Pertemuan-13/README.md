# B.1 Pemeriksaan Artefak Baseline P12 
 - Direktori sumber: `pertemuan-12/` 
 - Status aplikasi: Dapat dijalankan 
 - Tampilan profil dan navigasi: Berfungsi 
 - Formulir Kontak: Dapat ditampilkan 
 - Fitur READ: Data kontak berhasil ditampilkan 
 - Fitur CREATE: Data kontak baru berhasil disimpan 
 
Catatan hasil pemeriksaan: 
Aplikasi P12 dapat dijalankan melalui localhost. Data kontak dari tabel `tbl_kontak_2622500048` berhasil 
ditampilkan. Formulir tambah juga dapat digunakan untuk menyimpan data kontak baru. 
 
Status pemeriksaan: Berhasil 
 
Catatan kendala: Tidak ada

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan 
**Lokasi direktori proyek:** 
`C: \laragon \www\pwd\2622500048-PWD-SI1A-2627O\pertemuan-13\` 
 
**Hasil pemeriksaan struktur direktori:** 
 - `index.php`: Sesuai 
 - `fungsi.php`: Tersedia 
 - `koneksi.php`: Tersedia 
 - `script.js`: Tersedia
 - `style.css`: Tersedia 
 - `README.md`: Tersedia 
 - `db_pwd_2622500048.sql`: Tersedia 
 - Direktori `img/` dan berkas `foto-profil.jpg`: Tersedia
 
**Hasil pemeriksaan layanan:** 
 - Apache: Berjalan 
 - MySQL: Berjalan
 
**Alamat aplikasi P13:** 
 
`http://localhost/2622500048%20-%20PWD%20-%20SI1A%20-%202627O/2622500048-PWD-SI1A-2627O/Pertemuan-13/` 
 
**Hasil pengujian aplikasi:** 
 - Halaman utama: Dapat diakses
 - Tampilan profil dan navigasi: Sesuai 
 - Formulir Kontak: Dapat ditampilkan
 - Penyajian data kontak: Data berhasil ditampilkan

**Catatan hasil pemeriksaan:** 

Hasil pemeriksaan aktual: Aplikasi P13 dapat diakses melalui localhost dan data kontak dapat ditampilkan.

**Status pemeriksaan:** [Berhasil]
 
**Catatan kendala:**
[Tidak ada]
# B.3 Pemeriksaan Basis Data dan Tabel Kontak 
- Nama basis data: db_pwd_2622500048
- Nama tabel: tbl_kontak_2622500048 
- Atribut primary key: id 
- Tipe data id: INT 
- AUTO_INCREMENT: Ya 
- Jumlah record saat pemeriksaan: [2] 
- Record yang tersedia untuk pengujian: [2] 
Hasil pemeriksaan: Sesuai
- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Primary key dan AUTO_INCREMENT sesuai: Ya
- Record kontak tersedia: Ya
Catatan: [Tidak ada] 

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key 
**Hasil pemeriksaan tautan Edit:**
 
| ID Record | Tautan Edit | Parameter ID pada URL | Hasil | 
|---|---|---|---| 
| 1 | Dipilih | `id=1` | [Sesuai] |
| 2 | Dipilih | `id=2` | [Sesuai] |
 
**Contoh URL yang dihasilkan:** 
 - Record ID 1: `index.php?id=1#contact` 
 - Record ID 2: `index.php?id=2#contact` 
 
**Catatan hasil pengujian:** 
 
[Hasil pemeriksaan aktual: Nilai parameter ID pada URL sesuai dengan ID record yang dipilih dan tampilan diarahkan ke bagian formulir Kontak.]
 
**Status pengujian:** [Berhasil]
**Catatan kendala:** [Tidak ada]

## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET 
**Hasil pengujian:** 
 
| Parameter ID | Kondisi yang Diuji       | Hasil Aktual             | 
| ------------ | ------------------------ | ------------------------ | 
| `9`          | Bilangan bulat positif   | [Lolos validasi] | 
| `abc`        | Bukan bilangan bulat     | [Ditolak]       | 
| `0`          | Di bawah batas minimal 1 | [Ditolak]       | 
 
**Contoh URL yang diuji:** 
 - ID valid: `index.php?id=1#contact` 
 - ID tidak valid: `index.php?id=abc#contact` 
 - ID tidak valid: `index.php?id=0#contact` 
 
**Catatan hasil pengujian:** 
 
[Hasil aktual: ID valid tidak menghasilkan pesan kesalahan validasi dan nilai `abc` serta `0` menghasilkan pesan `ID data tidak valid.`.]
 
**Status pengujian:** [Berhasil]
**Catatan kendala:** [Tidak ada]