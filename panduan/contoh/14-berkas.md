# 14 — Berkas

~~~un
#masukan <standar.berkas>
program "Berkas":
    buat tersimpan = tulis_berkas("contoh.txt", "Isi awal");
    buat ukuran = ukuran_berkas("contoh.txt");
    buat isi = baca_berkas("contoh.txt");
    :cetak: tersimpan;
    :cetak: ukuran;
    :cetak: isi;
:selesai
:akhir
~~~

Gunakan file uji agar tidak menimpa data penting.