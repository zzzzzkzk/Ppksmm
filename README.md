# Company Website + CMS Integration Prototype

## Struktur
- `/index.html` — frontend website.
- `/cms/index.html` — CMS; akses melalui `https://USERNAME.github.io/REPOSITORY/cms/`.
- `/assets/css/site.css` dan `/assets/js/site.js` — frontend styles dan logic.
- `/cms/cms.css` dan `/cms/cms.js` — CMS styles dan logic.
- `/assets/images/` — gambar demo.

## Cara uji di GitHub Pages
1. Buat/pilih repository GitHub bernama misalnya `x`.
2. Upload seluruh isi folder ini ke root repository (pastikan `index.html` berada di root, bukan di dalam folder tambahan).
3. Aktifkan GitHub Pages dari branch utama dan folder root.
4. Buka frontend: `https://USERNAME.github.io/x/`.
5. Buka CMS: `https://USERNAME.github.io/x/cms/`.
6. Ubah produk/berita/featured/slider di CMS, tekan Simpan, lalu refresh frontend.

## Cara integrasi demo bekerja
CMS dan frontend memakai key `companyPrototypeDB_v1` pada `localStorage`. Karena CMS berada pada subpath domain yang sama, keduanya dapat membaca data browser yang sama. Path gambar disimpan relatif dari root frontend, misalnya `assets/images/product-a.svg`.

## Batasan penting
- Ini prototipe frontend statis untuk uji alur tampilan. Tidak memakai login, autentikasi, backend, database server, API, atau proteksi.
- `localStorage` bersifat per-browser dan per-origin. Data yang diubah di browser A tidak otomatis terlihat oleh pengunjung lain atau browser lain.
- Untuk upload gambar sungguhan, localStorage bukan penyimpanan permanen yang cocok. Prototipe ini menerima path gambar; letakkan gambar di `assets/images/` atau folder publik lain lalu masukkan path relatifnya.
- Setelah uji berhasil, tahap berikutnya adalah mengganti localStorage dengan API backend dan database/storage server.
- Jangan gunakan CMS demo ini untuk data publik atau produksi.
