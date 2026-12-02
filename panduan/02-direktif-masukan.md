# Cara kerja #masukan

Direktif #masukan ditempatkan sebelum blok program. Compiler menggabungkan modul atau berkas lain ke program yang sedang diproses.

## Modul standar

~~~un
#masukan <standar.layar>
#masukan <standar.matematika>
program "Contoh":
    buat nilai = mutlak(0 - 9);
    :standar:layar: cetak(nilai);
:selesai
:akhir
~~~

## Namespace platform dan linux

~~~un
#masukan <platform.android>
#masukan <linux.proses>
~~~

Nama dalam tanda kurung sudut mengikuti kelompok dan nama modul. Compiler juga menerima jalur berkas dengan tanda kutip, misalnya #masukan "pustaka/saya.un". Pastikan jalur relatif benar dari direktori proyek.