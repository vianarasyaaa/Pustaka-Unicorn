# Pustaka linux.perpindahankonteks.un

> Halaman dokumentasi. Repository ini tidak menyimpan implementasi atau binary.

## Ringkasan

Antarmuka sistem Linux tingkat rendah untuk komponen perpindahankonteks.un.

Panggilan Linux dapat dibatasi izin proses, konfigurasi kernel, SELinux, seccomp, dan lingkungan Termux.

## Cara memasukkan modul

Tempatkan direktif sebelum blok program:

~~~un
#masukan <linux.perpindahankonteks.un>
program "Contoh perpindahankonteks.un":
    # Panggil fungsi sesuai kebutuhan dan deklarasi pada versi compiler.
:selesai
:akhir
~~~

## Kapan digunakan

- Pilih modul ini ketika program membutuhkan kemampuan yang dijelaskan pada ringkasan.
- Periksa ketersediaan platform/izin sebelum memakai fungsi sistem.
- Gunakan halaman modul dan source versi compiler yang sedang dipakai untuk mencocokkan nama serta parameter fungsi.

## Referensi

- Nama impor: <linux.perpindahankonteks.un>
- Kelompok: linux
- [Berkas sumber pada repository compiler](https://github.com/vianarasyaaa/unicorn/blob/main/perpindahankonteks.un)
