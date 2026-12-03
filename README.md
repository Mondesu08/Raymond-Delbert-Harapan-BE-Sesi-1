# Kedai Rasa Senja — Halaman Menu Restoran

Study Case LnT Back-End: halaman web statis yang menampilkan menu restoran fiktif **Kedai Rasa Senja**, dilengkapi form pemesanan sederhana. Dibuat hanya dengan HTML dan CSS.

**Dibuat oleh:** Raymond Delbert Harapan

## Isi Repository

| File | Fungsi |
| --- | --- |
| `index.html` | Struktur halaman: header, menu Makanan Utama, Minuman, Dessert, form pemesanan, footer |
| `style.css` | Styling tabel, form, tombol, header, footer, dan tampilan di HP |
| `logo.svg` | Logo restoran, ditampilkan dengan tag `<img>` |

## Cara Menjalankan

1. Download atau clone repository ini.
2. Pastikan `index.html`, `style.css`, dan `logo.svg` berada di folder yang sama.
3. Buka `index.html` di browser (cukup double-click).

## Persyaratan yang Dipenuhi

### HTML
- [x] Struktur lengkap: `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`
- [x] `<h1>` untuk nama restoran
- [x] `<h2>` untuk kategori menu (Makanan Utama, Minuman, Dessert) dan judul form
- [x] `<table>` dengan kolom No, Nama Menu, dan Harga
- [x] `<form>` berisi input nama pelanggan, input email, textarea catatan pesanan, dan button submit
- [x] `<img>` untuk logo restoran
- [x] `<div>` untuk membungkus setiap bagian (header, section menu, section form, footer)

### CSS
- [x] Tabel: border, warna latar header, warna selang-seling, dan hover effect pada baris menu
- [x] Form: gaya untuk input, textarea, dan button, termasuk efek saat kolom diisi (focus)
- [x] Button dengan hover effect: warna latar berubah, muncul box-shadow, dan tombol sedikit terangkat
