# 10 — Teks

~~~un
#masukan <standar.teks>
program "Teks":
    buat judul = "VieUnicorn";
    buat n = panjang(judul);
    buat bagian = potong(judul, 0, 4);
    buat posisi = cari(judul, "Uni");
    :cetak: n;
    :cetak: bagian;
    :cetak: posisi;
:selesai
:akhir
~~~

Operasi tertentu menggunakan indeks byte.