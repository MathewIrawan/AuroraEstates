# Aurora Estates

Website katalog properti real estate modern berbasis single-file web application (`index.html`) yang terhubung langsung ke database **Supabase** (PostgreSQL) secara real-time dan di-deploy menggunakan **GitHub Pages**.

**Live Demo:** [https://mathewirawan.github.io/AuroraEstates/](https://mathewirawan.github.io/AuroraEstates/)

---

## Fitur Utama

* **Integrasi Database Live (Supabase)** — Mengambil data properti secara langsung dari tabel `"Properties"` dan `"Locations"` melalui REST API Supabase dengan konfigurasi Row Level Security (RLS) untuk akses baca publik (`SELECT`).
* **Mode Fallback (Demo Data)** — Dilengkapi data demo bawaan apabila koneksi database belum diatur atau sedang tidak dapat dijangkau, sehingga tampilan tetap utuh tanpa layar kosong.
* **Modal Konfigurasi Database** — Antarmuka khusus di navigasi atas untuk memasukkan atau memperbarui **Project URL** dan **Publishable / Anon Key** Supabase langsung dari browser tanpa perlu mengedit kode sumber.
* **Eksplorasi & Detail Properti** — Menampilkan katalog listing properti lengkap dengan informasi harga, spesifikasi, serta lokasi yang saling berelasi.
* **Arsitektur Single-File** — Seluruh struktur HTML, styling CSS, dan logika JavaScript dikemas dalam satu file `index.html` sehingga ringan, cepat dimuat, dan mudah di-deploy ke hosting statis mana pun.

---

## Teknologi yang Digunakan

* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Database & API:** Supabase (PostgreSQL + REST API + RLS)
* **Hosting & Deployment:** GitHub Pages

---

## Struktur Database (Supabase)

Aplikasi ini membutuhkan dua tabel utama pada schema `public`:

* **`"Locations"`** — Menyimpan data lokasi properti (kota, negara, atau wilayah).
* **`"Properties"`** — Menyimpan data listing properti yang terhubung ke tabel `"Locations"` melalui foreign key `location_id`.

### Konfigurasi Akses Publik (RLS & Grant)

Agar data dapat dibaca dari frontend menggunakan `publishable` / `anon` key, jalankan query berikut di **SQL Editor** Supabase:

```sql
ALTER TABLE "Properties" ENABLE ROW LEVEL SECURITY;
ALTER TABLE "Locations" ENABLE ROW LEVEL SECURITY;

GRANT USAGE ON SCHEMA public TO anon, authenticated;
GRANT SELECT ON TABLE "Properties" TO anon, authenticated;
GRANT SELECT ON TABLE "Locations" TO anon, authenticated;

DROP POLICY IF EXISTS "Public read Properties" ON "Properties";
CREATE POLICY "Public read Properties"
ON "Properties"
FOR SELECT
TO anon, authenticated
USING (true);

DROP POLICY IF EXISTS "Public read Locations" ON "Locations";
CREATE POLICY "Public read Locations"
ON "Locations"
FOR SELECT
TO anon, authenticated
USING (true);
