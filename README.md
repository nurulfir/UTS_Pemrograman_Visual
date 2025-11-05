## 👤 Profil Mahasiswa

| Atribut         | Keterangan            |
| --------------- | --------------------- |
| **Nama**        | Muhammad Nurul Firdaus       |
| **NIM**         | 312310495             |
| **Kelas**       | TI.23.A.5             |
| **Mata Kuliah** | Pemrograman Visual |
| **Link Youtube** | https://youtu.be/EFXJlCcGUWc |
| **Nama Project** | Digital Cell |


# Tugas UTS
# DIgital Cell — Deployment & Setup Guide

> Panduan instalasi & konfigurasi aplikasi **Digital Cell**  
> Berbasis **IIS**, **MongoDB**, dan **SQL Server**

---

## 🧰 Prasyarat

Pastikan environment kamu sudah memiliki:

- **Windows + IIS (Internet Information Services)**
- **.NET Runtime / Hosting Bundle** (sesuai versi aplikasi)
- **Microsoft SQL Server + SSMS**
- **MongoDB**
- (Opsional) **Git** untuk clone project

---

#### ⚙️ 1. Setup Database

#### 🗄️ 2. SQL Server
Buat database baru atau restore dari file backup `.bak`:


#### 🌐 3. Deploy ke IIS
Buka IIS Manager

Tambahkan Application Pool

Name: DigitalcellPool

.NET CLR: sesuai versi aplikasi

Tambahkan Website / App

Physical path: C:\inetpub\wwwroot\digitalcell

Binding: http — Port 9000

Gunakan App Pool: digitalcellPool

Set permission folder (jalankan via Command Prompt Administrator):

bash
Salin kode
icacls "C:\inetpub\wwwroot\digitalcell" /grant "IIS AppPool\digitalcellPool":(OI)(CI)M /T
Jalankan website dan akses di browser:
👉 http://localhost:9000/app#/

#### 🗃️ 4. Backup & Restore
Jenis	Perintah
SQL Server	BACKUP DATABASE digitalcellDB TO DISK='C:\backup\digitalcell.bak'
MongoDB	mongodump --db digitalcell_db -o C:\backup\

#### 🧾 5. Checklist Deploy
 .NET Hosting Bundle terinstall

 IIS App Pool & Site aktif (port 9000)

 Connection string sudah benar

 MongoDB & SQL Server aktif

 Aplikasi dapat diakses di
👉 http://localhost:9000/app#/

## 🖥️ Penjelasan Fungsi Setiap Tampilan UI Aplikasi

Berikut adalah penjelasan fungsi dari setiap tampilan (slide) pada aplikasi berbasis **MongoDB**, **SQL**, dan **IIS** yang berjalan di  
`http://localhost:9000/app#/`.

---

### 🖼️ 1. Halaman Login
<img width="1219" height="520" alt="image" src="https://github.com/nurulfir/UTS_Pemrograman_Visual/issues/2#issue-3583226315" />


**Fungsi:**  
Halaman ini berfungsi sebagai **gerbang utama** bagi pengguna untuk masuk ke sistem.  
Pengguna harus memasukkan **username** dan **password** yang valid agar dapat mengakses aplikasi.  
Sistem akan memverifikasi kredensial ke database sebelum mengizinkan akses.

**Alur:**  
1. Pengguna membuka aplikasi di `http://localhost:9000/app#/`.
2. Mengisi kolom username dan password.
3. Jika benar → diarahkan ke halaman **Dashboard**.
4. Jika salah → muncul notifikasi “Username atau Password salah”.

---

### 🏠 2. Dashboard
<img width="1361" height="615" alt="image" src="https://github.com/nurulfir/UTS_Pemrograman_Visual/issues/3#issue-3583227223" />



**Fungsi:**  
Dashboard berfungsi sebagai **halaman utama setelah login berhasil**, tempat pengguna melihat ringkasan sistem dan mengakses menu lain.  
Dari sini, pengguna dapat masuk ke halaman **Role Management**, **User Management**, atau **Menu Management**.

**Alur:**  
- Sistem menampilkan menu navigasi di sidebar kiri.  
- Pengguna memilih modul yang ingin dikelola.  
- Biasanya admin akan masuk ke menu “Sistem Manager” untuk melakukan pengaturan.

---
### 👩‍💻 3. User Management
<img width="1023" height="528" alt="image" src="https://github.com/nurulfir/UTS_Pemrograman_Visual/issues/4#issue-3583231488" />

**Fungsi:**  
Digunakan untuk **mengelola data pengguna** sistem.  
Admin dapat membuat, mengedit, menonaktifkan, atau menghapus akun pengguna.

**Alur:**  
1. Admin menambahkan user baru dengan nama, email, password, dan role.  
2. Setiap user memiliki hak akses sesuai role yang dipilih.  
3. Admin dapat mencari dan memperbarui data user.  
4. User dapat dinonaktifkan tanpa dihapus permanen.

---

### ⚙️ 4. Role Management
<img width="1106" height="571" alt="image" src="https://github.com/nurulfir/UTS_Pemrograman_Visual/issues/5#issue-3583233092" />

**Fungsi:**  
Halaman ini digunakan untuk **mengatur peran (role)** di dalam sistem.  
Setiap role menentukan hak akses pengguna terhadap fitur tertentu.

**Alur:**  
1. Admin melihat daftar role yang sudah ada (misal: Admin, Developer, User).  
2. Dapat menambah role baru dan menentukan hak aksesnya.  
3. Role bisa diubah atau dihapus sesuai kebutuhan.  
4. Data role disimpan di database agar sistem tahu batas akses tiap pengguna.

---

### 🧩 5. Menu Management
<img width="1096" height="568" alt="image" src="https://github.com/nurulfir/UTS_Pemrograman_Visual/issues/6#issue-3583234876" />

**Fungsi:**  
Berfungsi untuk **mengatur struktur menu aplikasi**, termasuk urutan, ikon, warna, dan hubungan antar menu (parent–child).

**Alur:**  
1. Sistem menampilkan daftar menu yang sudah ada.  
2. Admin dapat menambah menu baru (misal: Dashboard, Laporan, Pengaturan).  
3. Menentukan menu induk dan anak sesuai hierarki.  
4. Mengedit atau menghapus menu yang tidak diperlukan.

---

### 🧾 6. Menu Editor
<img width="1102" height="576" alt="image" src="https://github.com/nurulfir/UTS_Pemrograman_Visual/issues/7#issue-3583236265" />

**Fungsi:**  
Digunakan untuk **menambahkan atau mengedit menu** dari halaman Menu Management.  
Merupakan **form input lanjutan** untuk menentukan detail menu seperti ikon, warna, dan status aktif.

**Alur:**  
1. Admin mengisi nama menu dan memilih ikon serta warna.  
2. Jika menu memiliki induk, dapat dipilih dari dropdown Parent Menu.  
3. Mengatur apakah menu aktif atau tidak.  
4. Setelah disimpan, menu baru langsung muncul di daftar Menu Management.

---

### 🔄 Alur Keseluruhan Sistem UI
1. **Login** → Akses awal pengguna ke sistem.  
2. **Dashboard** → Pusat navigasi utama.  
3. **User Management** → Atur data akun pengguna.
4. **Role Management** → Atur hak akses pengguna.   
5. **Menu Management** → Atur struktur navigasi aplikasi.  
6. **Menu Editor** → Tambah atau ubah menu baru.

---

## Latar Belakang
Perkembangan teknologi informasi dan komunikasi yang begitu pesat telah membawa perubahan signifikan dalam berbagai aspek kehidupan manusia. Salah satu wujud nyata dari kemajuan tersebut adalah hadirnya smartphone, yang kini tidak hanya berfungsi sebagai alat komunikasi, tetapi juga sebagai sarana untuk bekerja, belajar, berbisnis, dan bersosialisasi. Melalui smartphone, manusia dapat terhubung satu sama lain tanpa batas ruang dan waktu.
Berdasarkan kondisi tersebut, muncul kebutuhan akan perangkat smartphone yang berkualitas dan sesuai dengan kebutuhan masyarakat modern. Melihat peluang ini, Digital Cell hadir sebagai platform penjualan smartphone yang bertujuan untuk menghubungkan manusia di seluruh dunia melalui akses teknologi digital. Melalui layanan yang inovatif dan informatif, Digital Cell berkomitmen untuk membantu masyarakat dalam memilih smartphone terbaik sesuai dengan preferensi dan kebutuhan mereka.
Dengan adanya Digital Cell, diharapkan masyarakat dapat memperoleh kemudahan dalam mendapatkan informasi serta melakukan pembelian smartphone secara efisien, aman, dan terpercaya. Selain itu, proyek ini juga berperan dalam mendukung transformasi digital dan memperluas konektivitas antarindividu di era globalisasi saat ini.


## Alasan Menggunakan Project Tersebut
Nama "Digital Cell" dipilih karena memiliki makna yang mencerminkan esensi dari teknologi komunikasi modern. Kata “Digital” menggambarkan era informasi yang serba cepat dan terhubung melalui teknologi berbasis internet, sedangkan kata “Cell” diambil dari istilah cellular phone atau ponsel seluler — simbol utama dari perangkat komunikasi masa kini. Kombinasi kedua kata tersebut menciptakan identitas yang kuat bagi proyek ini sebagai penyedia solusi komunikasi digital yang modern dan inovatif.
Tujuan utama dari proyek Digital Cell adalah untuk menjadi jembatan yang menghubungkan manusia di seluruh dunia melalui perangkat smartphone. Dalam era globalisasi dan digitalisasi, smartphone telah menjadi alat penting untuk membangun interaksi sosial, mengakses informasi, serta memperluas peluang ekonomi dan pendidikan. Melalui Digital Cell, diharapkan masyarakat dapat dengan mudah memperoleh smartphone berkualitas sesuai kebutuhan mereka, sekaligus berpartisipasi dalam perkembangan dunia digital yang semakin maju.
Dengan demikian, Digital Cell tidak hanya berfokus pada aspek penjualan perangkat, tetapi juga membawa misi sosial — yaitu mendukung konektivitas dan kemajuan teknologi sebagai sarana penyatu masyarakat global.

---

## Bisnis Proses
1. **Proses Transaksi**
- Pelanggan datang ke toko atau mengisi pesanan lewat sistem. 
- Data pemesanan disimpan ke dalam tabel PesanBarang. 
- Admin dapat mengedit atau menandai status pesanan sebagai “Selesai” jika 
- transaksi telah dikonfirmasi. 

2. **Proses Pembayaran**
- Setelah pesanan selesai, pelanggan melakukan pembayaran. 
- Admin mencatat transaksi ke dalam tabel Pembayaran, berisi ID pesanan, total 
bayar, tanggal bayar, dan status pembayaran (Lunas / Belum Lunas). 

3. **Manajemen Barang**
- Sistem memungkinkan admin untuk menambah, mengedit, dan menghapus data 
barang serta melihat harga satuan masing-masing. 

4. **Laporan**
- Admin dapat menampilkan laporan penjualan dan pembayaran berdasarkan periode 
tertentu.

---



📘 **Kesimpulan:**  
Semua tampilan saling terhubung dan membentuk sistem manajemen berbasis web yang terstruktur.  
Dengan pembagian halaman yang jelas, admin dapat dengan mudah mengatur pengguna, role, dan navigasi aplikasi secara efisien.
