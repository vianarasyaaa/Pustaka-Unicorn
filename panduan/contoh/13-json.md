# 13 — JSON sederhana

~~~un
#masukan <standar.json>
program "JSON":
    buat data = "{\"nama\":\"VieUnicorn\",\"versi\":2}";
    buat nama = json_teks(data, "nama");
    buat versi = json_angka(data, "versi");
    :cetak: nama;
    :cetak: versi;
:selesai
:akhir
~~~

Modul ini bukan parser JSON penuh.