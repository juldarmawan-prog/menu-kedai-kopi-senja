# Menu Kedai Kopi Senja ☕🌅

Aplikasi web menu sederhana yang menampilkan **3 rekomendasi menu berdasarkan cuaca saat ini**.

> ⚠️ Semua menu, deskripsi, dan harga di aplikasi ini adalah **data dummy** (contoh). Ganti di `js/menu.js`.

## Cara kerja
1. Browser meminta izin lokasi. Kalau ditolak, dipakai lokasi default **Jakarta**.
2. Cuaca saat ini diambil dari [Open-Meteo](https://open-meteo.com/) (gratis, tanpa API key).
3. Kode cuaca + suhu dipetakan ke 5 kondisi:

| Kondisi | Aturan |
|---|---|
| 🌧️ Hujan | kode gerimis/hujan/badai (prioritas tertinggi) |
| 🥶 Dingin | suhu ≤ 22°C |
| ☀️ Panas | langit cerah & suhu ≥ 30°C |
| 🌤️ Cerah | langit cerah & suhu < 30°C |
| ☁️ Berawan | selain di atas |

4. Setiap menu punya skor kecocokan 0–3 per kondisi (`cocok` di `js/menu.js`). Diambil 3 skor tertinggi, maksimal 2 dari kategori yang sama supaya bervariasi.
5. Pengunjung juga bisa memilih cuaca secara manual lewat tombol.

## Struktur
```
index.html          halaman utama
css/style.css       tampilan
js/menu.js          data menu dummy
js/recommend.js     logika rekomendasi (murni, bisa dites)
js/app.js           ambil lokasi & cuaca, render ke halaman
tests/              unit test (node:test)
```

## Menjalankan secara lokal
Tidak perlu build. Buka `index.html` langsung di browser, atau pakai server lokal:

```bash
python3 -m http.server 8080
```

Lalu buka http://localhost:8080

## Tes
```bash
npm test
```

## Mengganti menu
Edit array `MENU` di `js/menu.js`. Atur skor `cocok` (0–3) untuk `panas`, `cerah`, `berawan`, `hujan`, `dingin`.
