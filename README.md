# Photo Booth Maker

Aplikasi photobooth di browser: pilih template bingkai, ambil foto lewat kamera dengan hitung mundur otomatis, lalu unduh hasilnya sebagai satu gambar PNG. Semua berjalan di browser, tanpa server atau unggahan.

## Fitur

- 4 template bingkai: Nais, Boom, Mahal Kita, dan Nais Retro (3 sampai 4 foto per template)
- Posisi slot foto dideteksi otomatis dari area transparan di gambar template
- Kamera lewat `getUserMedia`, dengan hitung mundur 3 detik sebelum tiap foto
- Jumlah foto mengikuti jumlah slot template
- Tombol reset sesi untuk mengulang
- Unduh hasil akhir sebagai PNG

## Tech stack

- JavaScript (tanpa framework) dan CSS
- Canvas API dan MediaDevices API
- [Vite](https://vitejs.dev/) 5 untuk server pengembangan dan build

## Struktur

```
index.html       halaman utama
src/main.js      logika template, kamera, hitung mundur, dan penyusunan foto
src/style.css    tampilan
IMG_1689.PNG ... IMG_1692.PNG   gambar template bingkai
```

## Cara menjalankan

Butuh Node.js dan npm.

```bash
npm install
npm run dev
```

Buka alamat yang ditampilkan Vite (biasanya http://localhost:5173) dan izinkan akses kamera. Kamera hanya bisa dipakai di `localhost` atau lewat HTTPS.

Untuk build: `npm run build`, lalu `npm run preview` untuk mencoba hasilnya.

## Menambah template

Taruh gambar PNG bingkai dengan area foto transparan di root repo, import di bagian atas `src/main.js`, lalu tambahkan ke array `templates`.
