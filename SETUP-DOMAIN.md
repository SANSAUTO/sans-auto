# Pasang domain `sansauto.com` ke GitHub Pages

Repo: `https://github.com/sansauto/sans-auto` → situs: `https://sansauto.github.io/sans-auto/`
Tujuan akhir: **`https://sansauto.com`** (dan `www.sansauto.com`).

Semua file yang dibutuhkan **sudah disiapkan** di ZIP (`CNAME`, `index.html`, `sitemap.xml`, `robots.txt`, `manifest.webmanifest`). Tinggal upload + setting DNS.

---

## LANGKAH 1 — Upload file terbaru ke repo

1. Buka repo **sansauto/sans-auto**.
2. **Add file → Upload files**.
3. Ekstrak ZIP, lalu seret **semua isi folder** ke halaman upload (jangan file ZIP-nya).
4. Commit.
5. Pastikan file **`CNAME`** (tanpa ekstensi) ikut terunggah dan isinya hanya: `sansauto.com`

> Cara paling aman lewat Git:
> ```bash
> git clone https://github.com/sansauto/sans-auto.git
> # salin semua isi ZIP ke folder sans-auto
> git add -A && git commit -m "Domain sansauto.com + aset terpisah" && git push
> ```

## LANGKAH 2 — Setting GitHub Pages

**Settings → Pages**

| Kolom | Nilai |
|---|---|
| Source | Deploy from a branch |
| Branch | `main` |
| Folder | `/ (root)` |
| Custom domain | `sansauto.com` → **Save** |
| Enforce HTTPS | **centang** (muncul setelah DNS terverifikasi, ±15 menit–24 jam) |

Kalau `CNAME` sudah ada di repo, kolom Custom domain otomatis terisi.

## LANGKAH 3 — Setting DNS di Domainesia

Masuk **Domainesia → Panel → Domain → Kelola DNS** untuk `sansauto.com`, lalu **hapus** record default yang menunjuk ke parking/website Domainesia (biasanya A record `@` ke IP parking dan CNAME `www` ke `parking.domainesia.com`), kemudian buat record berikut:

### A. Untuk domain utama `sansauto.com` (A record)

| Type | Name / Host | Value / Tujuan | TTL |
|---|---|---|---|
| A | `@` | `185.199.108.153` | 3600 |
| A | `@` | `185.199.109.153` | 3600 |
| A | `@` | `185.199.110.153` | 3600 |
| A | `@` | `185.199.111.153` | 3600 |

> Empat IP itu milik GitHub Pages. Kalau panel Domainesia tidak mengizinkan 4 record A dengan nama sama, ulangi penambahan 4× (memang didukung).

### B. Untuk `www.sansauto.com` (CNAME)

| Type | Name / Host | Value / Tujuan | TTL |
|---|---|---|---|
| CNAME | `www` | `sansauto.github.io` | 3600 |

> **Penting:** isi CNAME adalah `sansauto.github.io` **tanpa** `/sans-auto`. Path repo tidak dipakai saat memakai custom domain.
> Kalau panel menolak nama dengan titik di akhir, tulis `sansauto.github.io` saja.

### C. JANGAN tambahkan CNAME untuk `@`
Ini kesalahan paling sering dan membuat domain utama tidak pernah aktif. Gunakan **A record** untuk `@`.

## LANGKAH 4 — Verifikasi (tunggu 15 menit – 24 jam)

Cek dari komputer Anda:

```bash
dig +short sansauto.com          # harus muncul 185.199.108-111.153
dig +short www.sansauto.com      # harus mengarah ke sansauto.github.io
curl -I https://sansauto.com     # harus 200 / 301
```

Atau buka: **https://sansauto.com** → halaman SANS Auto tampil, gembok HTTPS aktif.

Di **Settings → Pages** akan muncul tulisan hijau
`Your site is live at https://sansauto.com` dan centang **Enforce HTTPS** bisa diaktifkan.

## LANGKAH 5 — Redirect `www` (opsional tapi disarankan)

Kalau ingin `www.sansauto.com` otomatis pindah ke `sansauto.com`:
repo → **Settings → Pages → Custom domain** isi `sansauto.com`, lalu GitHub otomatis membuat redirect dari `www` ke non-www. Cukup pastikan CNAME `www` mengarah ke `sansauto.github.io`.

---

## Checklist cepat

- [ ] File `CNAME` ada di root repo, isinya `sansauto.com`
- [ ] A record `@` → 4 IP GitHub (185.199.108–111.153)
- [ ] CNAME `www` → `sansauto.github.io`
- [ ] Record parking Domainesia sudah dihapus
- [ ] GitHub Pages: branch `main`, folder `/ (root)`, Custom domain terisi
- [ ] Enforce HTTPS dicentang setelah DNS valid
- [ ] `https://sansauto.com` terbuka dengan gembok

## Kalau bermasalah

| Gejala | Penyebab & solusi |
|---|---|
| "Domain's DNS record could not be retrieved" | DNS belum propagasi (tunggu hingga 24 jam) atau A record salah |
| `sansauto.com` menampilkan halaman Domainesia | Record parking belum dihapus |
| Situs tampil tanpa CSS/gambar | Custom domain aktif tapi file aset belum terunggah — upload ulang seluruh isi ZIP |
| HTTPS tidak bisa dicentang | Tunggu DNS valid ±1 jam, lalu refresh halaman Settings → Pages |
| `www` tidak jalan | CNAME `www` harus `sansauto.github.io` (bukan IP, bukan `sansauto.com`) |

## Cara cek sudah benar dari dalam GitHub

**Settings → Pages** akan menampilkan:
- `Custom domain: sansauto.com` (DNS check successful)
- `Your site is published at https://sansauto.com`

Setelah itu, tautan lama `https://sansauto.github.io/sans-auto/` otomatis dialihkan ke domain baru oleh GitHub.
