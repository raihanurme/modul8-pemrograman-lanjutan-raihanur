# Modul 8: Enkapsulasi pada Python

Repositori ini berisi contoh dan latihan **enkapsulasi** dalam pemrograman berorientasi objek (OOP) menggunakan Python. Materi disusun untuk membantu pemula memahami cara mengatur akses dan perubahan data di dalam sebuah class.

## Apa itu enkapsulasi?

Enkapsulasi adalah cara mengelompokkan data dan aturan untuk mengolah data tersebut di dalam sebuah class. Misalnya, saldo rekening sebaiknya tidak diubah sembarangan. Class dapat menyediakan cara untuk membaca saldo dan method untuk menyetor atau menarik uang, sambil memeriksa apakah jumlahnya masuk akal.

Di Python, garis bawah pada nama atribut menunjukkan kebiasaan akses:

| Bentuk nama | Makna umum |
| --- | --- |
| `nama` | **Public**: boleh digunakan dari luar class. |
| `_nama` | **Protected**: sebaiknya digunakan dari dalam class atau class turunannya. Ini adalah konvensi, bukan larangan akses. |
| `__nama` | **Private**: Python mengubah nama atribut (name mangling) agar akses langsung tidak menjadi cara pemakaian normal. Ini bukan perlindungan keamanan mutlak. |

## Isi materi

| File | Materi |
| --- | --- |
| `KonsepEnkapsulasi.py` | Contoh atribut public dan protected pada class `Mahasiswa`. |
| `AccessModifiers.py` | Perbandingan public, protected, dan private. |
| `SingleDoubleUnderscore.py` | Perbedaan satu dan dua garis bawah serta contoh name mangling. |
| `PropertyDecorators.py` | Getter dan setter menggunakan `@property`, termasuk validasi nilai. |
| `LatihanAccessModifiers.py` | Simulasi rekening bank dengan saldo, deposit, dan penarikan. |
| `StudiKasusEnkapsulasi.py` | Validasi nomor telepon melalui property setter. |
| `TugasAccessModifiers.py` | Class `Student` dan `GraduateStudent`, enkapsulasi nilai, pewarisan, dan overriding method. |

## Cara menjalankan

Pastikan Python sudah terpasang. Buka terminal di folder repositori, lalu jalankan salah satu file, contohnya:

```bash
python PropertyDecorators.py
```

Di beberapa komputer, perintah Python mungkin bernama `python3`:

```bash
python3 PropertyDecorators.py
```

File `LatihanAccessModifiers.py` dan `TugasAccessModifiers.py` meminta masukan melalui terminal. Jalankan file tersebut dari terminal agar pertanyaan dan hasil program dapat terlihat.

## Urutan belajar yang disarankan

1. Baca `KonsepEnkapsulasi.py` untuk melihat atribut yang dapat diakses langsung.
2. Lanjutkan ke `AccessModifiers.py` untuk membandingkan jenis atribut.
3. Pelajari `SingleDoubleUnderscore.py` untuk memahami perilaku dua garis bawah di Python.
4. Baca `PropertyDecorators.py` dan perhatikan bagaimana setter memeriksa nilai sebelum menyimpannya.
5. Coba program rekening dan nomor telepon.
6. Akhiri dengan `TugasAccessModifiers.py` untuk melihat enkapsulasi bersama pewarisan class.

## Istilah penting

- **Class** adalah cetak biru untuk membuat objek.
- **Objek** adalah hasil yang dibuat dari sebuah class.
- `__init__` adalah method yang dijalankan saat objek dibuat.
- `self` merujuk pada objek yang sedang digunakan.
- **Getter** mengambil nilai melalui property.
- **Setter** mengatur nilai, dan dapat memeriksa nilai baru sebelum menyimpannya.
- `ValueError` digunakan pada contoh untuk memberi tahu bahwa nilai yang diberikan tidak sesuai aturan.
- **Pewarisan** memungkinkan class baru menggunakan perilaku class lain.
- **Overriding** adalah ketika class turunan menyediakan versinya sendiri untuk method dari class induk.

## Catatan untuk latihan

Property setter hanya menjalankan validasi ketika nilai diubah melalui property, misalnya `objek.nilai = 95`. Jika nilai awal disimpan langsung di dalam `__init__`, validasi setter belum tentu berjalan. Coba periksa alur program dan pikirkan bagaimana validasi juga dapat diterapkan saat objek pertama kali dibuat.

Program-program ini merupakan bahan belajar. Jalankan satu file pada satu waktu, ubah input, lalu amati hasilnya untuk memahami aturan yang diterapkan setiap class.
