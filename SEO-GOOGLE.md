# Panduan SEO — `sansauto.com`

Target kata kunci: **bengkel 4x4 solo raya, servis 4wd solo, bengkel mobil besar solo, spesialis 4wd solo, spesialis 4x4 solo raya, spesialis 4wd indonesia, derek 4wd, derek tol 4wd, servis mesin 4wd**

---

## 1. Apa yang SUDAH dipasang di website

| Elemen | Isi |
|---|---|
| `<title>` | Bengkel 4x4 & 4WD Solo Raya — SANS Auto Four Wheel Drive Karanganyar |
| `meta description` | Memuat servis 4WD, servis mesin 4x4, spesialis 4x4 Soloraya, bengkel mobil besar, derek 4WD, derek tol 4WD |
| `meta keywords` | 9 kata kunci target + variasi lokal |
| Structured data **AutoRepair + LocalBusiness** | alamat, koordinat, jam buka, areaServed (Solo Raya + Indonesia), 6 layanan (`makesOffer`), rating 5.0/22, `knowsAbout` = 9 kata kunci |
| Structured data **FAQPage** | 5 tanya-jawab relevan (muncul sebagai rich result di Google) |
| Canonical, OG, Twitter Card | `https://sansauto.com/` |
| Section baru **#layanan-daerah** | "Wilayah Layanan" + daftar 9 kata kunci dalam kalimat wajar |
| FAQ di halaman | 14 pertanyaan (5 di antaranya keyword-focused) |
| `sitemap.xml` | 7 URL section |
| `robots.txt` | mengizinkan semua crawler + menunjuk sitemap |
| Responsif & cepat | 146 KB HTML, aset terpisah, `loading="lazy"` |

> Catatan jujur: **tidak ada cara mengirim domain ke Google secara instan.** Yang bisa dilakukan: mendaftarkan sitemap (mempercepat penemuan), lalu membuat sinyal lokal (Google Business Profile) agar muncul di hasil "dekat saya". Peringkat ditentukan Google, bukan dikirim.

---

## 2. Langkah WAJIB — Google Search Console (±10 menit)

1. Buka **https://search.google.com/search-console**
2. Login dengan akun Google (sebaiknya akun bisnis, bukan pribadi).
3. Klik **Add property** → pilih **Domain** → tulis `sansauto.com` → **Continue**.
4. Google memberi **TXT record** seperti:
   `google-site-verification=xxxxxxxxxxxxxxxxxxxxx`
5. Buka **Domainesia → DNS Management**, tambahkan record:

   | Host Name | Record Type | Address |
   |---|---|---|
   | `@` | `TXT` | `google-site-verification=xxxx...` (tempel persis) |

   **Save Changes.** (Baris kosong di bawahnya biarkan, jangan diisi.)
6. Kembali ke Search Console → **Verify**. Kalau gagal, tunggu 10–30 menit lalu coba lagi (DNS perlu propagasi).
7. Setelah terverifikasi: menu **Sitemaps** → masukkan `sitemap.xml` → **Submit**.
8. Menu **URL Inspection** → tempel `https://sansauto.com/` → **Request Indexing**. Ulangi untuk `https://sansauto.com/#derek` dan `/#layanan-daerah` bila perlu.

**Alternatif verifikasi (tanpa DNS):** pilih **HTML tag** → salin `<meta name="google-site-verification" ...>` → tempel di `<head>` index.html → upload ulang. Atau **HTML file** → letakkan file verifikasi di root repo.

---

## 3. Langkah PALING berpengaruh untuk kata kunci "Solo Raya" — Google Business Profile

Untuk pencarian seperti *"bengkel 4x4 solo raya"* atau *"spesialis 4wd solo"*, Google **hampir selalu menampilkan peta/tiga bisnis terdekat** di atas hasil biasa. Tanpa Google Business Profile, peluang muncul di situ nol.

1. Buka **https://business.google.com** → **Add business**.
2. Nama bisnis: **SANS Auto Four Wheel Drive** (sama persis dengan papan nama — jangan tambah kata kunci di nama, Google bisa menangguhkan).
3. Kategori utama: **Auto repair shop**. Tambahan: *Truck repair shop*, *Auto electrical service*.
4. Alamat: Jl. Cempaka Raya Gang Goib, RT.015/RW.02, Balong, Wonorejo, Gondangrejo, Karanganyar, Jawa Tengah 57188.
5. Area layanan: tambahkan **Surakarta, Karanganyar, Sukoharjo, Boyolali, Klaten, Sragen, Wonogiri**.
6. Jam buka: Senin–Sabtu 08.00–17.00; Minggu 08.00–12.00 (perjanjian).
7. Situs: `https://sansauto.com`
8. Verifikasi (biasanya video/foto lokasi atau surat).
9. Setelah live, isi bagian **Services** dengan 9 layanan target (servis 4WD, servis mesin 4WD, derek 4WD, derek tol 4WD, bengkel mobil besar, dll).
10. Upload **minimal 10 foto** (bengkel, papan nama, mekanik bekerja, kendaraan 4x4) + **posting 1×/minggu** memakai kata kunci alami.

> Ini yang membuat bisnis muncul di paket peta Solo Raya. Rating Anda sudah **5,0 dari 22 ulasan** — modal besar; minta pelanggan lama menambah ulasan dengan menyebut jenis kendaraan ("servis 4WD di SANS Auto").

---

## 4. Hal yang mempercepat peringkat (jujur, realistis)

| Prioritas | Aksi | Dampak |
|---|---|---|
| Tinggi | Google Business Profile + ulasan | Muncul di peta Solo Raya |
| Tinggi | Daftar ke direktori: Google Maps, Waze, Bing Places, Apple Business Connect | Sinyal NAP (nama-alamat-telepon) konsisten |
| Sedang | Minta 5–10 pelanggan menulis ulasan menyebut "servis 4WD Solo" | Kata kunci di ulasan ikut dibaca |
| Sedang | Posting Facebook 1×/minggu, tautkan ke `sansauto.com/#layanan-daerah` | Backlink & trafik |
| Sedang | Buat 2–3 halaman artikel: "Biaya servis 4WD di Solo", "Kapan gardan 4WD perlu diservis" | Menangkap pencarian panjang |
| Rendah | Backlink dari bengkel rekan, komunitas off-road, forum 4x4 | Otoritas domain |

**Yang JANGAN dilakukan:** mengisi nama bisnis dengan tumpukan kata kunci ("SANS Auto Bengkel 4x4 4WD Derek Solo Raya"), menyembunyikan teks putih berisi kata kunci, atau membeli backlink murah. Semua itu berisiko penalti.

---

## 5. Cek keberhasilan (2–8 minggu)

- **Search Console → Performance**: lihat kata kunci yang mulai muncul (biasanya *"bengkel 4x4 karanganyar"* lebih dulu, lalu *"servis 4wd solo"*).
- **Google**: `site:sansauto.com` → harus muncul halaman Anda.
- **Google Maps**: cari `bengkel 4x4 solo raya` → cek posisi SANS Auto di paket peta.
- **Rich result**: cari `sansauto.com` → FAQ bisa muncul sebagai dropdown di hasil Google.

---

## 6. Setelah upload file SEO ini

File yang berubah: `index.html`, `sitemap.xml`, `robots.txt` (semua ada di ZIP).
Upload ulang ke repo → commit → lalu di Search Console klik **Sitemaps → Submit** dan **URL Inspection → Request Indexing**.
Perubahan biasanya terlihat di Google dalam **3 hari – 3 minggu**.
