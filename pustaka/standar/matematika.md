# Pustaka standar.matematika

## Tujuan

Modul matematika menyediakan operasi numerik dasar. Implementasi yang diperiksa memakai aritmetika bilangan bulat dan pendekatan untuk fungsi trigonometri.

## Fungsi

| Fungsi | Penjelasan |
|---|---|
| `mutlak(a)` | Menghasilkan nilai mutlak. |
| `terkecil(a, b)` | Mengembalikan nilai yang lebih kecil. |
| `terbesar(a, b)` | Mengembalikan nilai yang lebih besar. |
| `akar(n)` | Akar kuadrat bulat dibulatkan ke bawah. Nilai negatif menghasilkan 0. |
| `sinus(derajat)` | Perkiraan sinus untuk sudut derajat; hasil dikali 1000. |
| `kosinus(derajat)` | Perkiraan kosinus untuk sudut derajat; hasil dikali 1000. |
| `acak(batas)` | Angka dari 0 sampai batas-1; batas di bawah 1 menghasilkan 0. |

## Contoh: mutlak, minimum, maksimum

~~~un
#masukan <standar.matematika>
program "Dasar Matematika":
    buat nilai = mutlak(0 - 17);
    buat rendah = terkecil(12, 8);
    buat tinggi = terbesar(12, 8);
    :cetak: nilai;
    :cetak: rendah;
    :cetak: tinggi;
:selesai
:akhir
~~~

## Contoh: akar dan sinus

~~~un
#masukan <standar.matematika>
program "Akar dan Sinus":
    buat hasil_akar = akar(255);
    buat hasil_sinus = sinus(30);
    :cetak: hasil_akar;
    :cetak: hasil_sinus;
:selesai
:akhir
~~~

## Skala dan batas

Hasil 500 pada sinus/kosinus mewakili kira-kira 0,5 karena hasil dikali 1000. Algoritma sinus/kosinus adalah pendekatan, bukan floating-point presisi tinggi. Akar memakai bilangan bulat dan membulatkan ke bawah. Perhatikan luapan pada operasi bilangan besar.

[Source modul matematika](https://github.com/vianarasyaaa/unicorn/blob/main/bibit/pustaka/standar/matematika.un)