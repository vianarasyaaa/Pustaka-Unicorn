# Pustaka standar.layar

## Tujuan

Modul layar menyediakan masukan dan keluaran dasar untuk program: menulis teks, menampilkan bilangan bulat, membuat baris baru, membaca angka, dan membaca satu baris ke buffer.

## Fungsi

| Fungsi | Penjelasan |
|---|---|
| `tulis(teks)` | Menulis byte teks ke keluaran tanpa menambah baris baru otomatis. Mengembalikan jumlah byte yang ditulis. |
| `tulis_angka(angka)` | Menampilkan bilangan bulat. |
| `baris_baru()` | Menulis karakter newline. |
| `baca_angka()` | Membaca angka bulat dari masukan standar. Spasi awal dilewati. |
| `baca_baris(wadah, maks)` | Membaca baris ke buffer yang disediakan. Hasil berupa panjang data; -1 menandakan akhir masukan. |

## Contoh: keluaran

~~~un
#masukan <standar.layar>
program "Keluaran Layar":
    :standar:layar: tulis("Halo dari VieUnicorn");
    :standar:layar: baris_baru();
    :standar:layar: tulis_angka(2026);
    :standar:layar: baris_baru();
:selesai
:akhir
~~~

## Contoh: membaca angka

~~~un
#masukan <standar.layar>
program "Input Angka":
    buat umur = baca_angka();
    :standar:layar: tulis("Umur: ");
    :standar:layar: tulis_angka(umur);
    :standar:layar: baris_baru();
:selesai
:akhir
~~~

## Hal yang perlu diperhatikan

- `tulis` tidak menambahkan newline secara otomatis.
- Siapkan buffer yang cukup besar untuk `baca_baris`.
- Tangani nilai -1 sebagai akhir masukan.
- Fungsi input membaca dari stdin; untuk input interaktif, jalankan program pada terminal.

[Source modul layar](https://github.com/vianarasyaaa/unicorn/blob/main/bibit/pustaka/standar/layar.un)