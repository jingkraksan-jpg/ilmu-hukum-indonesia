# Ilmu Hukum Indonesia — server update

Repository ini adalah server auto-update aplikasi Android Ilmu Hukum Indonesia.
APK memeriksa `version.json`, mengunduh `index.html` + `data.js`, dan memverifikasi SHA-256 sebelum memasang — tanpa install ulang.

- `version.json` — manifest versi bundle/data + SHA-256
- `index.html`, `data.js` — bundle aplikasi dan snapshot data referensi hukum
- `data.json` — snapshot data yang sama dalam JSON

Data berasal dari sumber resmi/tepercaya; teks Bahasa Indonesia berwenang, English terjemahan tidak resmi. Tidak ada kredensial di repository ini.

## Permintaan tambah data

Pencarian di aplikasi yang belum ada hasilnya bisa dijadikan masukan lewat GitHub Issues berlabel `permintaan-data` (tombol "Minta ditambahkan" di aplikasi membuka formulir issue terisi otomatis). Permintaan diteliti dari sumber resmi dan ditambahkan ke database pada update berikutnya.

## Tombol Update aplikasi

Di aplikasi ada tombol khusus "Update aplikasi" (versi + data terbaru dari repository ini, terverifikasi SHA-256, tanpa install ulang) dan tombol "Update data terbaru" untuk berita resmi langsung dari HP.
