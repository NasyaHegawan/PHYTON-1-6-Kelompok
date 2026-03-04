# Praktikum OOP Python – Tugas 1 sampai 3

## Tugas Analisis 1
Ketika atribut `hero1.hp` diubah menjadi 500 setelah objek dibuat, nilai HP hero ikut berubah.
Hal ini terjadi karena atribut `hp` masih bersifat **public**, sehingga dapat diakses dan dimodifikasi langsung dari luar class.

## Tugas Analisis 2
Parameter `lawan` pada method `serang()` berupa **objek**, bukan string, agar method dapat:
- Mengakses atribut lawan (hp, name)
- Memanggil method lain seperti `diserang()`
Jika hanya string, interaksi antar objek tidak bisa terjadi.

## Tugas Analisis 3
Saat `super().__init__()` dihapus dari constructor `Mage`, muncul error:
`AttributeError: 'Mage' object has no attribute 'name'`

Hal ini terjadi karena constructor milik `Hero` tidak dijalankan, sehingga atribut dasar tidak terbentuk.
Fungsi `super()` berperan menghubungkan class anak dengan class induk agar data induk diwariskan dengan benar.

## Tugas Analisis 4 – Enkapsulasi
Atribut HP dibuat private menggunakan __hp agar tidak bisa diubah sembarangan.
Getter dan Setter digunakan untuk memastikan HP tidak bernilai negatif atau tidak wajar.
Percobaan akses menggunakan _Hero__hp masih bisa dilakukan (name mangling),
namun tidak dianjurkan karena melanggar prinsip enkapsulasi.

## Tugas Analisis 5 – Abstraction & Interface
Abstract Class GameUnit digunakan sebagai kontrak.
Semua class turunan wajib mengimplementasikan method serang() dan info().
Jika salah satu method tidak dibuat, maka class tersebut tidak bisa diinstansiasi.

## Tugas Analisis 6 – Polymorphism
Beberapa class Hero (Mage, Archer, Fighter, Healer) memiliki method serang()
dengan perilaku berbeda.
Tanpa mengubah kode looping, program tetap berjalan dengan baik.
Hal ini menunjukkan bahwa polymorphism membuat program fleksibel dan mudah dikembangkan.


## Tugas Kelompok
## Sistem Manajemen Inventaris "TechMaster"

### OOP Python (Abstraction, Encapsulation, Inheritance, Polymorphism)

------------------------------------------------------------------------

## 📌 Deskripsi Program

Program ini adalah simulasi sistem manajemen inventaris toko elektronik
bernama **TechMaster**.\
Program dibuat menggunakan konsep **Object Oriented Programming (OOP)**
di Python dan menerapkan 4 pilar utama OOP:

-   Abstraction\
-   Encapsulation\
-   Inheritance\
-   Polymorphism

Program dapat: - Menyimpan data barang elektronik\
- Menambah stok dengan validasi\
- Menghitung harga + pajak\
- Memproses transaksi pembelian\
- Menampilkan total tagihan

------------------------------------------------------------------------

## 🎯 Tujuan Tugas

Tugas ini bertujuan untuk:

1.  Memahami cara kerja Class dan Object\
2.  Menerapkan 4 Pilar OOP dalam Python\
3.  Membuat sistem inventaris sederhana berbasis OOP\
4.  Menggunakan Abstract Class\
5.  Membuat fitur keranjang belanja

------------------------------------------------------------------------

## 🧠 Konsep OOP yang Digunakan

### 1️⃣ Abstraction

Menggunakan Abstract Class `BarangElektronik` sebagai kerangka dasar.\
Class ini tidak bisa dibuat objek langsung dan memiliki abstract method
yang wajib dioverride.

### 2️⃣ Encapsulation

Atribut dibuat private menggunakan `__` (contoh: `__stok`).\
Data tidak bisa diubah sembarangan dan harus melalui method dengan
validasi.

### 3️⃣ Inheritance

Class `Laptop` dan `Smartphone` mewarisi `BarangElektronik`.\
Mereka memiliki atribut dasar yang sama, tetapi aturan pajak berbeda.

### 4️⃣ Polymorphism

Method `hitung_harga_total()` memiliki nama yang sama di setiap class,\
tetapi perhitungan pajaknya berbeda: - Laptop → 10% - Smartphone → 5%

------------------------------------------------------------------------

## 🛒 Fitur Program

✔ Setup data barang\
✔ Validasi stok (tidak boleh negatif)\
✔ Keranjang belanja\
✔ Cetak struk transaksi\
✔ Perhitungan total otomatis

------------------------------------------------------------------------

## 📂 Struktur Program

1.  Import modul ABC\
2.  Abstract Class: BarangElektronik\
3.  Class Laptop\
4.  Class Smartphone\
5.  Fungsi proses_transaksi()\
6.  Main Program (User Story)

------------------------------------------------------------------------

## 💡 Kesimpulan

Program ini berhasil menerapkan 4 Pilar OOP dalam sistem inventaris
sederhana.\
Struktur kode menjadi lebih terorganisir, aman, dan mudah dikembangkan.

------------------------------------------------------------------------
