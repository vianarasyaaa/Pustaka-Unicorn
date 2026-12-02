# Instalasi di Termux

Distribusi compiler yang didokumentasikan menargetkan Termux Android ARM64/aarch64.

~~~bash
pkg update -y
pkg install -y git coreutils
git clone https://github.com/vianarasyaaa/unicorn.git VieUnicorn
cd VieUnicorn
bash install-termux.sh
visya bantuan
~~~

Buat program pertama:

~~~bash
cat > halo.un <<'UN'
#masukan <standar.layar>
program "Halo Dunia":
    :standar:layar: cetak("Halo dari VieUnicorn!");
:selesai
:akhir
UN
visya jalankan halo.un
~~~

Pustaka sudah disertakan dalam distribusi compiler; tidak dipasang satu per satu. Repository dokumentasi ini tidak berisi runtime.