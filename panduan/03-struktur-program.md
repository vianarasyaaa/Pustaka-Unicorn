# Struktur program

~~~un
#masukan <standar.layar>
program "Nama Program":
    :standar:layar: cetak("Halo");
:selesai
:akhir
~~~

#masukan memilih pustaka. program membuka program bernama. :selesai menutup isi program dan :akhir menandai akhir berkas.

## Variabel

~~~un
program "Variabel":
    buat umur = 17;
    ubah umur = umur + 1;
    tetap BATAS = 100;
    :cetak: umur;
:selesai
:akhir
~~~

buat membuat variabel, ubah memperbarui nilai yang dapat diubah, dan tetap membuat konstanta.