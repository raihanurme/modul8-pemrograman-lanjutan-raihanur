# Modul 8: Enkapsulasi pada Python

Selamat datang! Repositori ini berisi materi praktikum Modul 8 tentang **enkapsulasi** dalam pemrograman berorientasi objek (OOP) menggunakan Python. Penjelasan di README ini dibuat sebagai teman belajar bagi pemula: mulai dari istilah dasar, contoh, cara menjalankan program, sampai latihan mandiri.

> Saran belajar: jangan hanya membaca. Jalankan satu file, ubah nilainya, lalu amati apa yang terjadi.

## Daftar isi

- [Tujuan belajar](#tujuan-belajar)
- [Persiapan dan cara menjalankan](#persiapan-dan-cara-menjalankan)
- [Bekal dasar OOP](#bekal-dasar-oop)
- [Apa itu enkapsulasi?](#apa-itu-enkapsulasi)
- [Public, protected, dan private di Python](#public-protected-dan-private-di-python)
- [Property, getter, dan setter](#property-getter-dan-setter)
- [Panduan setiap file](#panduan-setiap-file)
- [Kesalahan yang mungkin ditemui](#kesalahan-yang-mungkin-ditemui)
- [Catatan penting dari contoh](#catatan-penting-dari-contoh)
- [Latihan mandiri](#latihan-mandiri)
- [Glosarium](#glosarium)

## Tujuan belajar

Setelah mempelajari contoh-contoh di sini, kamu diharapkan dapat:

1. Menjelaskan mengapa data objek sebaiknya tidak selalu diubah secara langsung.
2. Mengenali penamaan atribut public, protected, dan private di Python.
3. Menggunakan property untuk membaca atau mengubah data.
4. Memahami bagaimana setter dapat memeriksa nilai sebelum menyimpannya.
5. Mengikuti enkapsulasi pada contoh rekening bank, nomor telepon, dan mahasiswa.
6. Mengenali hubungan enkapsulasi dengan pewarisan dan overriding method.

## Persiapan dan cara menjalankan

Kamu memerlukan Python 3. Buka terminal di folder repositori. Untuk memastikan Python tersedia, coba:

```bash
python --version
```

Di Windows, perintah berikut juga sering tersedia:

```powershell
py --version
```

Jalankan sebuah file dengan perintah seperti:

```powershell
py .\KonsepEnkapsulasi.py
```

Atau, jika perintah `python` yang tersedia:

```bash
python KonsepEnkapsulasi.py
```

Jalankan **satu file pada satu waktu**. File `LatihanAccessModifiers.py` dan `TugasAccessModifiers.py` akan bertanya melalui terminal, jadi gunakan terminal yang bisa menerima input.

## Bekal dasar OOP

Modul ini memakai beberapa istilah OOP. Tidak perlu menghafalnya sekaligus; gunakan tabel ini sebagai pengingat.

| Istilah | Penjelasan sederhana |
| --- | --- |
| **Class** | Cetak biru atau rancangan untuk membuat objek. |
| **Objek** | Sesuatu yang dibuat berdasarkan class. |
| **Atribut** | Data yang dimiliki objek, misalnya nama atau nilai. |
| **Method** | Fungsi yang dimiliki class, misalnya menampilkan nilai atau menarik saldo. |
| `self` | Rujukan ke objek yang sedang menjalankan method. |
| `__init__` | Method khusus yang berjalan ketika objek baru dibuat. |

Contoh sederhana:

```python
class Mahasiswa:
    def __init__(self, nama):
        self.nama = nama

mahasiswa1 = Mahasiswa("Rina")
print(mahasiswa1.nama)
```

`Mahasiswa` adalah class. Baris `Mahasiswa("Rina")` membuat objek. `self.nama` menyimpan atribut pada objek tersebut, dan `mahasiswa1.nama` membaca nilainya.

## Apa itu enkapsulasi?

**Enkapsulasi** adalah cara menyimpan data dan aturan untuk mengelola data itu bersama-sama di dalam class. Class dapat menentukan bagaimana data dibaca dan perubahan apa yang diperbolehkan.

Bayangkan saldo rekening. Jika saldo dapat diubah sesuka hati, seseorang bisa saja mengisinya dengan angka negatif. Lebih baik class rekening menyediakan cara untuk membaca saldo dan method untuk melakukan deposit atau penarikan, lalu memeriksa jumlahnya.

Tanpa aturan:

```python
rekening.saldo = -500
```

Dengan enkapsulasi, class menyimpan saldo dan menyediakan jalur perubahan yang memeriksa nilai. Inilah gagasan yang dicontohkan oleh property dan method pada materi ini.

## Public, protected, dan private di Python

Python menggunakan pola penamaan untuk menunjukkan bagaimana sebuah atribut sebaiknya digunakan:

| Contoh | Sebutan | Cara memahami |
| --- | --- | --- |
| `nama` | **Public** | Boleh dipakai langsung dari luar class. |
| `_nilai` | **Protected** | Garis bawah satu adalah tanda untuk programmer: sebaiknya dipakai dari dalam class atau class turunannya. Python tetap mengizinkan akses langsung. |
| `__jurusan` | **Private** | Dua garis bawah di depan membuat Python melakukan *name mangling*. Atribut ini tidak ditujukan untuk diakses langsung dari luar class. |

### Public

```python
mahasiswa.nama = "Rina"
print(mahasiswa.nama)
```

Kode di luar class dapat membaca dan mengubah atribut public.

### Protected

```python
print(mahasiswa._nilai)
```

Kode ini bisa berjalan di Python, tetapi garis bawah satu memberi tanda bahwa atribut tersebut bukan bagian dari antarmuka yang sebaiknya dipakai sembarang kode luar.

### Private dan name mangling

Jika class memiliki `self.__jurusan`, Python mengubah nama internalnya menjadi kurang lebih `_NamaClass__jurusan`. Pada contoh `Mahasiswa`, bentuknya adalah `_Mahasiswa__jurusan`.

Karena itu, akses langsung seperti `mahasiswa.__jurusan` biasanya menghasilkan `AttributeError`. Secara teknis name mangling masih bisa dilihat seperti ini:

```python
mahasiswa._Mahasiswa__jurusan
```

Namun, cara tersebut **bukan** cara pemakaian normal yang dianjurkan. Gunakan method atau property yang disediakan class.

> Penting: Python tidak memakai public/protected/private sebagai pagar keamanan yang mutlak. Garis bawah adalah konvensi dan bantuan untuk menghindari akses yang tidak disengaja, bukan cara menyembunyikan rahasia atau kata sandi.

## Property, getter, dan setter

Property memberi cara membaca atau mengubah atribut dengan bentuk yang terasa seperti atribut biasa, sambil menjalankan method di belakangnya.

Contoh dari materi:

```python
class Mahasiswa:
    def __init__(self, nilai):
        self.__nilai = nilai

    @property
    def nilai(self):
        return self.__nilai

    @nilai.setter
    def nilai(self, nilai_baru):
        if 0 <= nilai_baru <= 100:
            self.__nilai = nilai_baru
        else:
            raise ValueError("Nilai harus di antara 0 dan 100")
```

Cara menggunakannya:

```python
mahasiswa = Mahasiswa(90)
print(mahasiswa.nilai)  # membaca nilai: getter berjalan

mahasiswa.nilai = 95    # mengubah nilai: setter berjalan
```

Perhatikan bahwa property dipakai tanpa tanda kurung: `mahasiswa.nilai`, bukan `mahasiswa.nilai()`.

### Apa yang dilakukan getter dan setter?

1. `@property` menandai method `nilai` sebagai getter.
2. Saat program membaca `mahasiswa.nilai`, getter mengembalikan `self.__nilai`.
3. `@nilai.setter` menandai method yang dijalankan saat ada penugasan `mahasiswa.nilai = ...`.
4. Setter memeriksa bahwa nilai baru berada di antara 0 dan 100.
5. Jika sesuai, nilai disimpan. Jika tidak, `ValueError` diberikan dan perubahan ditolak.

`raise ValueError(...)` artinya program memberi tahu bahwa nilai yang diberikan tidak sesuai aturan. Jika program tidak menangani error tersebut, eksekusi berhenti dan pesan error ditampilkan.

## Panduan setiap file

Urutan berikut disarankan untuk belajar dari konsep yang paling sederhana menuju contoh yang lebih lengkap.

### 1. [`KonsepEnkapsulasi.py`](./KonsepEnkapsulasi.py)

File ini membuat objek `Mahasiswa` dengan atribut public `nama` dan protected `_nilai`.

- `mahasiswa1.nama` dapat dibaca langsung karena public.
- Method `tampilkan_nilai()` mengembalikan teks berisi nilai.
- Nilai disimpan sebagai `_nilai` untuk menunjukkan konvensi protected.

Coba ubah `90` menjadi nilai lain. Perhatikan bahwa protected tetap dapat diakses dalam Python, walaupun sebaiknya tidak dijadikan kebiasaan dari luar class.

### 2. [`AccessModifiers.py`](./AccessModifiers.py)

File ini memperlihatkan tiga bentuk nama sekaligus: `nama`, `_nilai`, dan `__jurusan`.

- Nama dan `_nilai` ditampilkan langsung.
- Akses langsung ke `__jurusan` sengaja dijadikan komentar karena biasanya tidak digunakan seperti itu.
- Method `tampilkan_jurusan()` menjadi jalur yang disediakan class untuk membaca jurusan.

Saat baris `print(mahasiswa1.__jurusan)` diaktifkan, program akan gagal karena atribut itu tidak tersedia dengan nama tersebut dari luar class.

### 3. [`SingleDoubleUnderscore.py`](./SingleDoubleUnderscore.py)

File ini membandingkan `_nilai` dan `__jurusan`. Contoh `_Mahasiswa__jurusan` menunjukkan hasil name mangling.

Tujuan contoh terakhir adalah membantu memahami cara Python mengubah nama atribut private. Dalam program sehari-hari, gunakan property atau method class, bukan nama hasil mangling itu.

### 4. [`PropertyDecorators.py`](./PropertyDecorators.py)

File ini menyimpan nilai sebagai `__nilai`, lalu menyediakan property `nilai`.

- `print(mahasiswa1.nilai)` membaca nilai.
- `mahasiswa1.nilai = 95` mengubah nilai melalui setter.
- Nilai di luar rentang 0–100 ditolak dengan `ValueError`.

Coba ubah nilai yang diberikan ke setter menjadi `101`. Amati pesan error dan lihat baris kode yang menghasilkannya.

### 5. [`LatihanAccessModifiers.py`](./LatihanAccessModifiers.py)

File ini membuat simulasi rekening bank dengan class `BankAccount`.

- `owner_name` adalah nama pemilik.
- `__balance` menyimpan saldo secara private.
- Property `balance` digunakan untuk membaca saldo dan memiliki setter yang menolak saldo negatif.
- `deposit(amount)` menambahkan jumlah positif.
- `withdraw(amount)` mengurangi saldo jika jumlah penarikan tidak melebihi saldo.

Setelah menjalankan file, masukkan nama, saldo awal, lalu pilih `deposit`, `withdraw`, atau `keluar`. Contoh alur:

```text
Masukkan nama pemilik rekening: Rina
Masukkan saldo awal: 100000
Pilih aksi (deposit/withdraw/keluar): deposit
Masukkan jumlah yang ingin didepositkan: 25000
Saldo setelah deposit: 125000.0
```

Program menggunakan `float(input(...))` agar jumlah uang dapat berupa angka desimal. Untuk mengakhiri program, pilih `keluar`.

### 6. [`StudiKasusEnkapsulasi.py`](./StudiKasusEnkapsulasi.py)

File ini menyimpan nomor telepon sebagai `__telepon`, lalu menyediakan property `telepon`.

Setter memeriksa dua hal:

1. Panjang teks harus 12 karakter.
2. Semua karakternya harus angka.

Nomor telepon disimpan sebagai teks, bukan angka, karena angka nol di depan merupakan bagian dari nomor. Jika nomor diubah menjadi bilangan bulat, nol di depannya dapat hilang.

Coba berikan nomor yang kurang dari 12 digit atau mengandung huruf. Setter akan menolak nilai itu dengan `ValueError`.

### 7. [`TugasAccessModifiers.py`](./TugasAccessModifiers.py)

File ini menggabungkan enkapsulasi dengan pewarisan.

- `Student` menyimpan nama dan nilai.
- Property `grade` menyediakan getter dan setter yang membatasi nilai ke 0–100.
- `GraduateStudent` adalah class turunan dari `Student` dan menambahkan `thesis_title`.
- `super().__init__(name, grade)` menjalankan inisialisasi dari class induk.
- `display_student()` pada `GraduateStudent` menggantikan method dengan nama sama dari `Student`. Ini disebut **overriding**.

Program meminta jenis mahasiswa. Masukkan `student` atau `graduatestudent`, lalu isi informasi yang diminta. Perhatikan perbedaan hasil tampilan untuk kedua jenis objek.

## Kesalahan yang mungkin ditemui

| Pesan atau gejala | Penyebab yang mungkin | Yang bisa dicoba |
| --- | --- | --- |
| `python` atau `py` tidak dikenali | Python belum terpasang atau belum ada di PATH. | Pasang Python 3, lalu coba buka terminal baru dan jalankan `python --version` atau `py --version`. |
| `AttributeError` saat membaca `__jurusan` | Atribut private tidak ditujukan untuk diakses dengan nama langsung dari luar class. | Gunakan method yang disediakan, seperti `tampilkan_jurusan()`. |
| `ValueError` untuk nilai atau nomor telepon | Nilai tidak memenuhi aturan setter. | Periksa rentang nilai atau jumlah digit sesuai pesan program. |
| `ValueError` saat mengisi angka | Program mengharapkan angka tetapi menerima teks yang tidak bisa diubah menjadi angka. | Masukkan angka; jangan menambahkan huruf atau simbol mata uang. |
| Pilihan rekening dianggap tidak valid | Teks pilihan tidak sesuai pilihan yang ditampilkan. | Ketik `deposit`, `withdraw`, atau `keluar`. |

## Catatan penting dari contoh

Contoh-contoh dibuat untuk belajar konsep, jadi ada beberapa perilaku yang baik untuk diperhatikan:

- Setter memvalidasi nilai **ketika nilai diubah melalui property**. Jika `__init__` menyimpan nilai langsung ke atribut internal, validasi setter belum tentu berjalan saat objek pertama kali dibuat.
- Pada `Student`, nilai awal disimpan langsung ke `self.__grade`. Jadi validasi setter `grade` berlaku saat nilai diubah lewat `student.grade = ...`, tetapi constructor belum memakainya.
- Pada `BankAccount`, saldo awal juga disimpan langsung. Property setter `balance` tidak otomatis dipanggil saat `__init__` membuat objek.
- Method `withdraw()` menerima jumlah `0` karena kondisinya memakai `0 <= amount`. Coba pikirkan apakah aturan program seharusnya menolak penarikan nol.
- Akses `__atribut` bukan perlindungan keamanan. Jangan mengandalkan garis bawah untuk melindungi data rahasia.

Catatan ini bukan berarti semua contoh salah. Ini adalah kesempatan untuk membaca alur program dan melihat bagian mana yang dapat dikembangkan.

## Latihan mandiri

Coba kerjakan latihan berikut setelah memahami file-file di atas:

1. Di `PropertyDecorators.py`, coba set nilai ke `-1` dan `101`. Mengapa keduanya ditolak?
2. Tambahkan property setter untuk nama di class `Mahasiswa`, misalnya agar nama tidak boleh berupa teks kosong.
3. Ubah validasi nomor telepon agar menerima nomor dengan jumlah digit yang berbeda. Bagian mana yang perlu diubah?
4. Pada program rekening, tambahkan pilihan untuk menampilkan saldo tanpa melakukan transaksi.
5. Ubah aturan penarikan agar jumlah `0` ditolak. Kondisi apa yang perlu diperbaiki?
6. Pada `Student`, buat constructor menggunakan property agar nilai awal juga diperiksa. Coba berikan nilai `120` dan amati hasilnya.
7. Tambahkan atribut atau method pada `GraduateStudent`, lalu tampilkan informasinya.

**Petunjuk:** cari setter (`@nama.setter`) atau kondisi `if` yang memeriksa nilai. Ubah satu bagian kecil, simpan file, lalu jalankan kembali.

## Glosarium

| Istilah | Arti |
| --- | --- |
| Enkapsulasi | Mengelompokkan data dan aturan pengelolaannya di dalam class. |
| Atribut | Data milik objek. |
| Method | Fungsi milik class atau objek. |
| Getter | Method yang membaca nilai melalui property. |
| Setter | Method yang mengatur atau memvalidasi nilai melalui property. |
| Validasi | Pemeriksaan apakah masukan memenuhi aturan. |
| `ValueError` | Error yang digunakan contoh saat nilai tidak sesuai. |
| Name mangling | Perubahan nama internal untuk atribut dengan dua garis bawah di depan. |
| Pewarisan | Membuat class baru berdasarkan class yang sudah ada. |
| Class induk | Class yang mewariskan perilakunya. |
| Class turunan | Class yang menerima perilaku dari class induk dan dapat menambah atau mengubahnya. |
| `super()` | Cara memanggil perilaku class induk dari class turunan. |
| Overriding | Menyediakan implementasi baru untuk method class induk di class turunan. |

## Ringkasan

- Enkapsulasi membantu class mengatur bagaimana data dibaca dan diubah.
- Di Python, `_nama` dan `__nama` adalah petunjuk konvensi, bukan pagar keamanan mutlak.
- Property membuat getter dan setter dapat digunakan dengan sintaks atribut biasa.
- Setter dapat memeriksa data sebelum menyimpannya.
- Jalankan contoh satu per satu, ubah input, dan amati hasilnya agar konsep lebih mudah dipahami.
