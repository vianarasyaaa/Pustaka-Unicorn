# Pustaka platform.wasm32.un

> Halaman dokumentasi. Repository ini tidak menyimpan implementasi atau binary.

## Ringkasan

Kemampuan platform untuk arsitektur, ABI, perangkat, atau antarmuka wasm32.un.

Ketersediaan bergantung pada target, ABI, arsitektur, driver, dan fitur perangkat.

## Cara memasukkan modul

Tempatkan direktif sebelum blok program:

~~~un
#masukan <platform.wasm32.un>
program "Contoh wasm32.un":
    # Panggil fungsi sesuai kebutuhan dan deklarasi pada versi compiler.
:selesai
:akhir
~~~

## Kapan digunakan

- Pilih modul ini ketika program membutuhkan kemampuan yang dijelaskan pada ringkasan.
- Periksa ketersediaan platform/izin sebelum memakai fungsi sistem.
- Gunakan halaman modul dan source versi compiler yang sedang dipakai untuk mencocokkan nama serta parameter fungsi.

## Referensi

- Nama impor: <platform.wasm32.un>
- Kelompok: platform
- [Berkas sumber pada repository compiler](https://github.com/vianarasyaaa/unicorn/blob/main/wasm32.un)
