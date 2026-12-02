# Membuat pustaka sendiri

Simpan fungsi yang ingin dipakai ulang dalam berkas .un.

~~~text
proyek/
├── utama.un
└── pustaka/
    └── salam.un
~~~

Isi pustaka/salam.un:

~~~un
:fungsi salam():
    :cetak: "Halo dari pustaka sendiri!";
    :kembalikan: 0;
:tutup:
~~~

Isi utama.un:

~~~un
#masukan "pustaka/salam.un"
program "Pemakai Pustaka":
    salam();
:selesai
:akhir
~~~

Jalankan dari direktori proyek agar jalur relatif sesuai. Hindari nama fungsi yang bertabrakan.