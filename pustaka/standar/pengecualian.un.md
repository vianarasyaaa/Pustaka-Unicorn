# Pustaka standar.pengecualian.un

> Halaman dokumentasi. Repository ini tidak menyimpan implementasi atau binary.

## Ringkasan

Utilitas pustaka standar untuk bidang pengecualian.un.

Pustaka umum untuk program lintas kebutuhan.

## Cara memasukkan modul

Tempatkan direktif sebelum blok program:

~~~un
#masukan <standar.pengecualian.un>
program "Contoh pengecualian.un":
    # Panggil fungsi sesuai kebutuhan dan deklarasi pada versi compiler.
:selesai
:akhir
~~~

## Kapan digunakan

- Pilih modul ini ketika program membutuhkan kemampuan yang dijelaskan pada ringkasan.
- Periksa ketersediaan platform/izin sebelum memakai fungsi sistem.
- Gunakan halaman modul dan source versi compiler yang sedang dipakai untuk mencocokkan nama serta parameter fungsi.

## Referensi

- Nama impor: <standar.pengecualian.un>
- Kelompok: standar
- [Berkas sumber pada repository compiler](https://github.com/vianarasyaaa/unicorn/blob/main/pengecualian.un)
