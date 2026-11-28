# Ruang 60 Detik (Timeloop)

Game puzzle 3D first-person yang berjalan langsung di browser. Kamu terkunci di satu ruangan yang meledak tepat 60 detik setelah kamu masuk. Lalu waktu mengulang, dan hanya ingatanmu yang tersisa.

**Main sekarang:** https://muhzarx.github.io/timeloop/

> Link di atas aktif setelah GitHub Pages dinyalakan (lihat bagian [Deploy](#deploy-ke-github-pages)).

## Cara bermain

Pintu keluar di dinding utara dikunci dengan kode 3 angka. Tiap angka hanya muncul sesaat pada waktu dan tempat tertentu:

| Waktu | Kejadian | Lokasi |
|-------|----------|--------|
| Detik 10 | Lukisan jatuh dan menampakkan angka | Dinding barat |
| Detik 28 | Ponsel berdering dan menampilkan angka | Meja |
| Detik 45 | Jam berdentang dan menampilkan angka | Dinding timur |

Kamu harus berada di dekat objeknya dan menghadap ke arahnya saat kejadian berlangsung. Angka yang sudah kamu lihat otomatis tercatat di buku catatan (pojok kanan atas) dan tetap tersimpan di putaran berikutnya. Kodenya diacak setiap game dimuat ulang.

Setelah semua angka diketahui, dekati pintu, tekan **E**, lalu masukkan kodenya. Waktu tetap berjalan saat keypad terbuka.

## Kontrol

| Tombol | Fungsi |
|--------|--------|
| `W` `A` `S` `D` | Berjalan |
| Mouse (klik layar dulu) | Melihat sekitar |
| Tombol panah | Melihat sekitar (alternatif) |
| `E` | Memakai keypad di dekat pintu |

Game ini dibuat untuk desktop. Kontrol sentuh untuk HP belum tersedia.

## Menjalankan secara lokal

Tidak perlu build atau install apa pun.

```bash
git clone https://github.com/Muhzarx/timeloop.git
cd timeloop
```

Lalu buka `index.html` di browser. Three.js dimuat dari CDN, jadi perlu koneksi internet.

## Deploy ke GitHub Pages

1. Pastikan `index.html` ada di root repo.
2. Buka **Settings → Pages**.
3. Pada *Source*, pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
4. Klik **Save** dan tunggu beberapa menit sampai situsnya aktif.

## Teknologi

- [Three.js](https://threejs.org/) r128 untuk rendering 3D
- Web Audio API untuk efek suara
- HTML, CSS, dan JavaScript dalam satu file, tanpa framework

## Rencana pengembangan

- [ ] Lebih banyak kejadian yang saling berkaitan
- [ ] Kode yang harus dipecahkan lewat petunjuk, bukan hanya dilihat
- [ ] Kontrol sentuh untuk HP
- [ ] Beberapa ruangan dengan tingkat kesulitan berbeda

## Kontribusi

Saran dan pull request dipersilakan. Untuk perubahan besar, buka issue dulu supaya bisa didiskusikan.

## Lisensi

Belum ditentukan. Tambahkan file `LICENSE` (misalnya MIT) sesuai keinginanmu.
