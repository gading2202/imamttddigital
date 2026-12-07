# Verifikasi tanda tangan ECDSA

## Menyiapkan GitHub Pages

1. Jalankan `python 2_keygen_and_sign.py`. Skrip membuat PDF bertanda tangan dan menyalin `public_key.pem` serta `CV_Signature.json` ke folder `docs` (halaman `verify.html` sudah ada di sana).
2. Terbitkan isi folder `docs` melalui **Settings → Pages → Deploy from a branch**, pilih `main` dan folder `/docs`.
3. QR pada PDF membuka `https://gading2202.github.io/imamttddigital/verify.html`. Jika alamat repo Pages berbeda, ubah `VERIFY_PAGE_URL` di `2_keygen_and_sign.py`, lalu jalankan ulang skrip dan terbitkan kembali isi `docs`.

Mode QR memverifikasi paket tanda tangan dan hash yang ditandatangani, tanpa menerbitkan PDF. Untuk memastikan file yang diterima cocok dengan hash tersebut, unggah PDF pada portal; berkas diperiksa di browser dan tidak dikirim ke server.

Terbitkan hanya berkas publik dari `docs`. Jangan unggah `keys/private_key.pem` atau memublikasikan seluruh folder proyek ke repositori publik. Untuk demo publik, gunakan repositori Pages khusus yang hanya berisi isi `docs`.
