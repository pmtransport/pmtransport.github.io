# PM Transport

Website rental mobil PM Transport, Sekupang, Batam. Satu halaman statis (HTML, CSS, JavaScript), tanpa proses build, siap dipasang di GitHub Pages.

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Halaman website |
| `images/` | Foto armada (9 mobil) |
| `404.html` | Halaman jika alamat salah |
| `robots.txt` | Petunjuk untuk mesin pencari |
| `sitemap.xml` | Daftar halaman untuk Google |
| `.nojekyll` | Agar GitHub Pages menampilkan file apa adanya |

## Yang perlu diisi atau diganti

1. **Alamat website** (`GANTI-DOMAIN-ANDA`), di 3 file:
   - `index.html`: 3 tempat (canonical, og:url, dan data bisnis "url")
   - `sitemap.xml`: 1 tempat
   - `robots.txt`: 1 tempat

   Tulisan `https://` sudah ada, jadi ganti hanya bagian `GANTI-DOMAIN-ANDA` dengan alamat tanpa `https://`:
   - GitHub Pages: `username.github.io/pm-transport`
   - Domain sendiri: `pmtransport.com`

   Contoh hasil akhir: `https://username.github.io/pm-transport/` dan `https://username.github.io/pm-transport/sitemap.xml`.
2. **Nomor WhatsApp**: sudah 0877-9785-9610. Kalau berubah, cari `6287797859610` dan `0877-9785-9610` lalu ganti.
3. **Alamat kantor**: sudah Villa Sampurna 1 Blok J No. 13, Sekupang, Batam. Cari `Villa Sampurna` di `index.html` jika ingin mengubah.
4. **Foto mobil**: ganti file di `images/` dengan foto unit asli, nama file dan format sama (misalnya `agya.jpg`). Foto saat ini adalah foto katalog.
5. **Jumlah kursi New Hiace Premio**: cek di `index.html` (cari `13 sampai 15 kursi`).
6. **Jam operasional**: belum ada di halaman. Tambahkan jika diperlukan.

## Cara memasang di GitHub Pages (tanpa perintah komputer)

1. Buat akun di github.com, lalu tekan **New repository**.
2. Isi nama `pm-transport`, pilih **Public**, lalu **Create repository**.
3. Tekan **uploading an existing file**, lalu tarik semua isi folder ini (termasuk folder `images`; file `.nojekyll` boleh dilewati jika tidak terlihat). Tekan **Commit changes**.
4. Buka **Settings**, lalu **Pages**. Pada **Source** pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1 sampai 3 menit. Alamat website tampil di halaman yang sama: `https://USERNAME.github.io/pm-transport/`.
6. Isi alamat tersebut pada langkah "Yang perlu diisi" nomor 1, lalu unggah ulang file yang diubah.

## Setelah website aktif

1. Buat profil di **Google Business Profile** (business.google.com) dan cantumkan alamat website.
2. Daftarkan website di **Google Search Console** (search.google.com/search-console), kirim `sitemap.xml`, lalu **Minta pengindeksan** untuk alamat utama.
3. Pantau klik dan kunjungan lewat menu **Performa** di keduanya.
