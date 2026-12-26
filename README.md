# 📦 Paket Keliling — Courier Life Simulator

Demo game mobile browser yang dibuat dengan HTML, CSS, dan JavaScript murni. Tidak memerlukan instalasi, framework, server, atau API.

## Cara menjalankan
1. Ekstrak ZIP.
2. Buka `index.html` di browser untuk mencoba (atau gunakan GitHub Pages).
3. Di HP, gunakan tombol arah pada layar.
4. Dekati ikon gudang/pelanggan lalu tekan **INTERAKSI**.
5. Ambil paket di gudang, antar ke pelanggan, dapatkan uang dan XP.

## Cara upload ke GitHub menggunakan HP
1. Buat repository baru di GitHub, misalnya `paket-keliling`.
2. Pilih **Add file → Upload files**.
3. Ekstrak ZIP terlebih dahulu, lalu unggah `index.html`, `README.md`, dan `LICENSE` ke root repository.
4. Buka **Settings → Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main` dan folder `/ (root)`, lalu tekan **Save**.
7. Tunggu proses publikasi. URL game akan muncul di halaman Pages, biasanya `https://USERNAME.github.io/paket-keliling/`.

## Kontrol
- HP: tombol panah di layar.
- Komputer: WASD atau tombol panah.
- Interaksi: tombol INTERAKSI di layar, atau `E` / `Space`.
- GAS: tahan tombol ⚡ untuk bergerak lebih cepat.

## Tampilan mobile v1.1
- HUD lebih ringkas dan responsif untuk layar HP.
- Panel misi tidak lagi menutupi area permainan secara berlebihan.
- Tombol kontrol diberi jarak aman dari bagian bawah browser.
- Ukuran teks dan tombol menyesuaikan layar kecil.

## Isi demo
- Kota Suka Jaya dengan jalan, bangunan, pepohonan, gudang, dan NPC.
- Kendaraan kurir yang bisa dikendalikan.
- Lima tujuan pengiriman.
- Sistem ambil dan antar paket.
- Hadiah uang dan XP, level pemain.
- Peta mini, tutorial, dan antarmuka responsif.

## Catatan
Ini adalah prototype 2D top-down bergaya ilustrasi, bukan build Unity 3D. Data progres belum disimpan permanen; memuat ulang halaman akan memulai demo dari awal. Demo ini sengaja dibuat tanpa aset eksternal agar mudah diunggah dan dijalankan dari GitHub Pages.
