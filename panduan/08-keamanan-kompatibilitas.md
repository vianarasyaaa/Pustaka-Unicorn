# Keamanan dan kompatibilitas

- standar: perhatikan validasi input, kapasitas buffer, dan luapan angka.
- platform: periksa arsitektur, ABI, driver, dan dukungan fitur target.
- linux: antarmuka sistem rendah dapat dibatasi izin, konfigurasi kernel, SELinux, seccomp, atau lingkungan Termux.

Jangan memakai fungsi kriptografi dan generator acak umum untuk keamanan tanpa memeriksa tujuan implementasinya. Uji file dan jaringan pada data percobaan.