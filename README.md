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
