# ECONOCODE – Menu Digital Kantin Sekolah

Website responsif (HTML + CSS + JavaScript murni, tanpa instalasi) untuk menampilkan menu kantin, keranjang, dan pemesanan.

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` + `app.js` | Halaman pengunjung (Beranda, Menu, Keranjang, Penjual, Tentang Kami) |
| `admin.html` + `admin.js` | Halaman admin (kelola menu, pesanan, profil penjual, pengaturan) |
| `store.js` | Penyimpanan data (localStorage), dipakai kedua halaman |
| `style.css` | Seluruh tampilan (krem, cokelat tua, oranye) |

## Cara menjalankan

**Di komputer (paling mudah):** ekstrak ZIP, lalu buka `index.html` dengan Chrome/Edge.
Catatan: sebagian browser memisahkan data antar file lokal. Jika menu yang Anda tambah di `admin.html` tidak muncul di `index.html`, jalankan lewat server lokal:

```
cd folder-econocode
python3 -m http.server 8000
```
lalu buka `http://localhost:8000`.

**Agar bisa dibuka di HP (disarankan):** unggah semua file ke hosting statis gratis, misalnya Netlify Drop (drop.netlify.com), GitHub Pages, atau Cloudflare Pages. Buka alamat yang diberikan di Chrome Android.

## Cara memakai

**Admin** – buka `admin.html` (ada tautan "Admin" di bagian bawah website).
- PIN awal: `1234` → segera ganti di tab **Pengaturan**.
- Tab **Menu** → tombol **＋ Tambah Menu** (juga ada tombol mengambang di pojok kanan bawah).
- Di formulir: pilih foto (dari galeri/kamera HP), isi nama, harga rupiah, kategori, deskripsi, lalu **Simpan**.
- Tombol **Edit** mengubah nama/foto/harga/deskripsi, **Habis/Tersedia** menandai stok, **Hapus** menghapus menu.
- Menu contoh bertanda "contoh" — hapus satu per satu atau semuanya lewat Pengaturan → **Hapus Menu Contoh**.
- Tab **Profil Penjual**: nama, foto, jenis makanan, info usaha, jam buka, lokasi, nomor WhatsApp.
- Tab **Pesanan**: daftar pesanan, ubah status (baru → diproses → selesai).

**Pengunjung** – buka `index.html`: cari/saring menu, tekan **+ Keranjang**, atur jumlah di halaman Keranjang, isi nama pemesan, lalu **Konfirmasi Pesanan**. Pesanan tersimpan dan, bila nomor WhatsApp penjual diisi, muncul tombol untuk mengirim pesanan ke WhatsApp penjual.

## Penting: cara data disimpan

Data disimpan di **localStorage browser** pada perangkat yang dipakai. Artinya:
- Data tetap ada setelah halaman dimuat ulang.
- Menu yang Anda isi di satu HP/browser **tidak otomatis terlihat** di HP/browser lain.
- Gunakan **Pengaturan → Unduh Cadangan** secara berkala, dan **Pulihkan Cadangan** untuk memindahkan data.
- PIN admin hanya pengaman tampilan, bukan keamanan tingkat server.

Agar menu dan pesanan terhubung ke semua HP pembeli, website perlu backend (misalnya Firebase atau Supabase). Seluruh akses data sudah dipusatkan di `store.js`, jadi cukup mengganti isi file tersebut tanpa mengubah tampilan.
