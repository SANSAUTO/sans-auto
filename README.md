# SANS Auto Four Wheel Drive — Website

Landing page statis (satu halaman) untuk **SANS Auto Four Wheel Drive**, bengkel mobil & 4x4 di
Gondangrejo, Karanganyar, Jawa Tengah.

- HTML + CSS + JavaScript murni, **tanpa build step, tanpa dependency**.
- Responsif untuk HP, tablet (termasuk iPad), dan desktop.
- Semua kontak mengarah ke WhatsApp (tombol & gelembung mengambang).

## Struktur

```
index.html               Halaman utama (HTML + CSS + JS inline)
manifest.webmanifest     Manifest PWA (ikon, nama, theme color)
assets/
  brand/                 Logo SANS Auto (beberapa ukuran) + foto papan nama
  gmaps/                 Foto lokasi dari Google Maps (galeri & foto lokasi)
  media/                 Foto yang dipakai di hero, galeri, dan section Facebook
uploads/                 Foto papan nama asli (sumber logo)
```

## Menjalankan secara lokal

Cukup buka `index.html` di browser, atau jalankan server statis:

```bash
python3 -m http.server 8080
# buka http://localhost:8080
```

## Deploy ke GitHub Pages

1. Buat repository baru, lalu unggah seluruh isi folder ini (`git init`, `git add .`, `git commit`, `git push`).
2. Buka **Settings → Pages**.
3. Pada **Source** pilih **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Simpan. Situs akan tersedia di `https://<username>.github.io/<repo>/`.

## Catatan

- Nomor telepon tidak ditampilkan di halaman; semua kontak lewat WhatsApp.
- Perbarui teks/jadwal langsung di `index.html`.
