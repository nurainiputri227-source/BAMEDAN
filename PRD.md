# Product Requirements Document (PRD)
## Landing Page BAMEDAN – Bata Merah Premium

---

## 1. Ringkasan Produk

| **Aspek** | **Detail** |
|-----------|-------------|
| **Nama Proyek** | Landing Page BAMEDAN – Bata Merah Berkualitas |
| **Merek** | BAMEDAN (Instagram: `@bamedan33`) |
| **Warna Utama** | Palet Merah Bata Premium (#C62828, #EF5350, #8E1C1C) |
| **Tujuan Utama** | Menampilkan profil produk, membangun kredibilitas, dan mendorong konversi pesanan via WhatsApp |
| **Target Pengguna** | Kontraktor, tukang bangunan, pengembang properti, dan pemilik rumah di Pulau Jawa |

---

## 2. Latar Belakang & Tujuan Bisnis

### Latar Belakang
BAMEDAN adalah produsen dan penyuplai batu bata merah berkualitas tinggi yang melayani pengiriman ke seluruh wilayah Pulau Jawa. Saat ini, BAMEDAN memiliki kehadiran digital di Instagram (`@bamedan33`), namun belum memiliki situs web resmi sendiri. Untuk memperluas jangkauan pasar dan meningkatkan kredibilitas di mata kontraktor besar maupun pengembang properti, diperlukan sebuah *landing page* yang profesional, estetis, dan berorientasi pada konversi langsung ke WhatsApp.

### Tujuan Bisnis
1. **Meningkatkan Konversi**: Mengubah lalu lintas dari media sosial, iklan berbayar, dan pencarian organik menjadi interaksi chat WhatsApp (leads).
2. **Membangun Kredibilitas & Kepercayaan**: Menghadirkan profil usaha dengan desain premium dan modern (tidak murahan) untuk meyakinkan pembeli skala besar.
3. **Mempermudah Akses Informasi**: Menyediakan informasi produk, area pengiriman (seluruh Jawa), keunggulan, dan bukti sosial secara terstruktur dalam satu halaman (*single-page layout*).

---

## 3. Pengguna & Skenario Penggunaan

| **Persona** | **Kebutuhan** | **Skenario** |
|-------------|---------------|---------------|
| **Kontraktor / Developer Proyek** | Membutuhkan pasokan bata merah volume besar, konsisten, pengiriman tepat waktu, dan harga grosir yang bersaing. | Mengakses landing page, memverifikasi bahwa jangkauan pengiriman mencakup lokasi proyeknya di Jawa Barat, melihat kualitas bata di galeri, dan menekan tombol WhatsApp untuk meminta penawaran harga 50.000 unit bata. |
| **Mandor / Tukang Bangunan** | Memerlukan bata merah cepat untuk proyek berjalan, memastikan bata padat dan tidak mudah pecah. | Membuka landing page lewat ponsel, membaca bagian keunggulan (tahan cuaca & api, padat), lalu menekan tombol WA melayang (sticky) untuk menanyakan ketersediaan stok hari ini. |
| **Pemilik Rumah (B2C)** | Mencari bata merah berkualitas tinggi untuk membangun/merenovasi rumah pribadi agar kokoh jangka panjang. | Menemukan situs dari Google, tertarik dengan tampilan visual yang rapi dan terpercaya, membaca testimoni, lalu menghubungi admin WA untuk berkonsultasi mengenai kebutuhan jumlah bata. |

---

## 4. Panduan Desain & Referensi Visual (Berdasarkan Gambar Acuan)

Desain *landing page* BAMEDAN akan mengadaptasi estetika modern, bersih, dan premium dari gambar referensi yang dilampirkan (desain aplikasi properti/finansial *Estateo*), disesuaikan dengan identitas merah brand BAMEDAN.

```mermaid
graph TD
    Ref[Desain Referensi Estateo] --> Typography[Kombinasi Tipografi Sans-Serif + Serif Italics]
    Ref --> Glassmorphism[Elemen Floating & Glassmorphic Cards]
    Ref --> Structure[Grid Layout Rapi & Border Radius Halus]
    Ref --> Badges[Badge Pill Aksen & Highlight Kontras]
    
    Typography --> Bamedan[Aplikasi pada Brand BAMEDAN]
    Glassmorphism --> Bamedan
    Structure --> Bamedan
    Badges --> Bamedan
```

### A. Tipografi & Gaya Judul
*   **Referensi Acuan**: Penggunaan teks tebal sans-serif dikombinasikan dengan kata-kata kunci miring menggunakan font serif yang elegan (misalnya: *"Discover high-growth property investments"* atau *"Invest Today in a Dream House"*).
*   **Implementasi BAMEDAN**: 
    *   Judul utama hero akan menggunakan format serupa: **"Bata Merah Premium untuk Bangunan *Kokoh & Berkelas*"** (kata *Kokoh & Berkelas* menggunakan font serif miring seperti Playfair Display / Georgia dengan warna aksen merah terang).
    *   Subjudul dan teks deskriptif menggunakan font sans-serif modern yang sangat mudah dibaca (Inter / Poppins / Montserrat).

### B. Header & Navigasi Utama
*   **Referensi Acuan**: Menu navigasi atas berbentuk pill melayang (*floating pill-shaped header*) yang minimalis dengan latar belakang semi-transparan (glassmorphism).
*   **Implementasi BAMEDAN**: Menu navigasi melayang berwarna putih transparan dengan border merah tipis yang berisi tautan ke section: Beranda, Keunggulan, Galeri, Area Pengiriman, dan tombol hubungi.

### C. Statistik & Social Proof
*   **Referensi Acuan**: Kartu-kartu kecil melayang (*floating cards*) yang menampilkan metrik visual dengan ikon modern dan tumpukan avatar pengguna (*overlapping avatars*).
*   **Implementasi BAMEDAN**:
    *   Menampilkan metrik Instagram dalam bentuk kartu glassmorphic merah samar: `1+ Update Produk`, `20+ Pengikut`, `14+ Diikuti`.
    *   Tumpukan avatar melingkar dari followers Instagram yang merekomendasikan/mengikuti (seperti `nasgor.mawut1`, `dw_mghfrh`, dll.) untuk memvalidasi aspek *social proof*.

### D. Layout Keunggulan & Layanan
*   **Referensi Acuan**: Penggunaan kartu-kartu grid ber-border halus dengan efek hover lembut dan ikon monokrom/berwarna senada yang elegan.
*   **Implementasi BAMEDAN**: Bagian keunggulan dikemas dalam 3-4 kartu minimalis dengan sudut membulat (*border-radius: 16px*), bayangan tipis, dan ikon SVG khusus berwarna merah tua untuk setiap poin keunggulan.

### E. Galeri Produk
*   **Referensi Acuan**: Grid kartu properti dengan label badge status di pojok atas (seperti "Under Offer" atau "Rented") dan informasi ringkas di bagian bawah.
*   **Implementasi BAMEDAN**: Foto-foto bata merah berkualitas tinggi disajikan dalam kartu galeri dengan label badge status seperti "Ready Stock", "Bata Presisi", atau "Pengiriman Terlaris", lengkap dengan tombol aksi mikro untuk memperbesar foto atau langsung memesan tipe tersebut.

---

## 5. Persyaratan Fungsional (Struktur Halaman Utama)

*Landing page* dirancang sebagai satu halaman penuh (*Single Page Application / SPA*) yang tersusun dari section berikut:

### 5.1 Hero Section
*   **Logo & Brand**: Teks logo **BAMEDAN** menggunakan font tebal dengan efek warna merah gelap gradien (#b22222 ke #c62828) serta bayangan halus.
*   **Tagline Utama**: *"Bata Merah Berkualitas Tinggi – Siap Kirim ke Seluruh Pulau Jawa"* dengan variasi gaya teks serif miring pada bagian penekanan.
*   **Aksen Visual**: Background berupa perpaduan gradien merah-ke-putih bersih atau gambar samar dinding bata merah estetis dengan kontras yang disesuaikan.
*   **Tombol CTA Utama**: Tombol berukuran besar berwarna merah menyala (#EF5350) yang memiliki efek transisi/hover dinamis dan ikon WhatsApp. 
    *   *Link WhatsApp*: `https://wa.me/6285784811125?text=Halo%20BAMEDAN%2C%20saya%20mau%20pesan%20bata%20merah`

### 5.2 Social Proof & Statistik Section
*   **Instagram Data Badge**: Kartu informasi statistik digital:
    *   `20+ Pengikut Aktif`
    *   `14+ Mengikuti`
    *   `Update Produk Terkini`
*   **Followers Highlight**: Representasi visual avatar lingkaran tumpang tindih untuk akun pengikut riil seperti `nasgor.mawut1`, `dw_mghfrh`, dll.

### 5.3 Keunggulan Produk Section
Menampilkan 4 keunggulan utama bata merah BAMEDAN menggunakan layout kartu grid interaktif:
1.  **Kualitas Premium & Presisi**: Bata merah padat hasil pembakaran sempurna, berdimensi rapi dan presisi untuk efisiensi semen.
2.  **Daya Tahan Tinggi**: Tahan cuaca ekstrem, tahan api standar bangunan komersial, kokoh untuk jangka panjang.
3.  **Jangkauan Pengiriman Luas**: Armada pengiriman siap mengantar pesanan langsung sampai ke lokasi proyek di seluruh Pulau Jawa.
4.  **Harga Kompetitif**: Penawaran harga produsen langsung (grosir) yang bersaing untuk pembelian skala menengah hingga besar.

### 5.4 Galeri Produk
*   Koleksi 3-4 gambar pilihan berasio 16:9 dengan fitur *lazy loading* untuk optimalisasi performa:
    *   Foto tumpukan bata merah presisi di tempat produksi.
    *   Foto *close-up* tekstur bata untuk menunjukkan kepadatan pori-pori.
    *   Foto pemuatan bata ke truk pengiriman BAMEDAN.
*   Setiap gambar memiliki deskripsi singkat di bawahnya.

### 5.5 Area Pengiriman (Service Area)
*   Representasi visual peta Pulau Jawa dengan penanda (highlight) area jangkauan pengiriman BAMEDAN.
*   Daftar teks provinsi yang dilayani:
    *   DKI Jakarta
    *   Jawa Barat
    *   Banten
    *   Jawa Tengah
    *   DI Yogyakarta
    *   Jawa Timur

### 5.6 Testimoni / Rating Singkat
*   Kutipan ulasan pelanggan (bisa disadur dari percakapan WhatsApp yang telah disetujui konsumen).
*   Visualisasi rating bintang emas (rata-rata rating `4.9/5` dari ulasan pembeli).

### 5.7 Footer Section
*   Informasi kontak lengkap yang dapat diklik (Nomor WhatsApp: `+62 857-8481-1125`).
*   Tautan media sosial: Instagram `@bamedan33` (terbuka di tab baru).
*   Teks hak cipta: `© 2025 BAMEDAN – Bata Merah Indonesia. All Rights Reserved.`

### 5.8 Tombol WhatsApp Melayang (Sticky CTA)
*   Tombol melayang berlogo WhatsApp di sudut kanan bawah layar yang aktif saat pengguna melakukan scroll (terutama pada perangkat mobile).
*   Menyertakan efek animasi denyut (*pulse*) halus untuk memancing interaksi tanpa mengganggu keterbacaan konten.

---

## 6. Persyaratan Non-Fungsional

| **Kategori** | **Spesifikasi Teknis** |
|--------------|------------------------|
| **Kinerja (Performance)** | *   Waktu muat pertama (First Contentful Paint) < 2 detik.<br>*   Optimasi gambar melalui format WebP dan kompresi tanpa mengurangi kualitas visual.<br>*   Skor performa Google Lighthouse minimal 80. |
| **Keamanan** | *   Implementasi protokol HTTPS secara wajib.<br>*   Sanitasi input jika di kemudian hari ditambahkan formulir interaktif. |
| **SEO & Metadata** | *   **Meta Title**: `BAMEDAN – Bata Merah Berkualitas Kirim Seluruh Jawa`<br>*   **Meta Description**: `Produsen bata merah berkualitas tinggi untuk konstruksi kokoh. Harga bersaing dan siap kirim ke Jakarta, Bandung, Semarang, Surabaya, dan seluruh Pulau Jawa. Hubungi kami sekarang via WhatsApp!` <br>*   **LocalBusiness Schema**: Implementasi JSON-LD terstruktur untuk mengidentifikasi BAMEDAN sebagai bisnis lokal di mesin pencari. |
| **Palet Warna Brand** | *   **Warna Primer (60%)**: Abu-abu sangat terang (#F5F5F5) dan Putih Bersih untuk background agar terkesan luas dan bersih.<br>*   **Warna Sekunder (30%)**: Merah Bata Tua (#C62828 atau #8E1C1C) untuk judul, teks penting, dan aksen visual.<br>*   **Warna Aksen (10%)**: Merah Terang (#EF5350) untuk tombol CTA utama dan badge interaktif.<br>*   **Warna Teks**: Abu-abu Gelap (#212121) untuk teks paragraf demi keterbacaan yang nyaman. |
| **Tipografi** | *   Sistem Font: Sans-serif modern (Inter / Poppins) untuk elemen UI standar dan tubuh teks.<br>*   Sistem Font Judul: Serif klasik-modern (Playfair Display / Georgia) untuk memberikan aksen elegan pada kata kunci judul utama. |
| **Responsivitas** | *   Wajib menggunakan pendekatan *Mobile-First Design*.<br>*   Ukuran tombol minimal 48px x 48px pada perangkat mobile agar mudah ditekan jari. |

---

## 7. Arsitektur Informasi & Alur Pengguna (User Flow)

```
[ Pengunjung Masuk ke Situs Web ]
              │
              ▼
[ Hero Section: Membaca Tagline & Melihat Kredibilitas Awal ] ──► ( Klik CTA Hero ) ──┐
              │                                                                      │
              ▼                                                                      │
[ Membaca Keunggulan Produk & Melihat Bukti Sosial (Pengikut Instagram) ]              │
              │                                                                      │
              ▼                                                                      │
[ Meninjau Galeri Foto Bata & Wilayah Pengiriman Pulau Jawa ] ──► ( Klik CTA Galeri ) ─┤
              │                                                                      │
              ▼                                                                      │
[ Menggulir ke Footer / Memperhatikan Sticky Button WA ] ─────► ( Klik Sticky WA ) ────┤
                                                                                     │
                                                                                     ▼
                                                                  [ Mengarahkan ke WhatsApp ]
                                                                  - Nomor: +62 857-8481-1125
                                                                  - Pre-filled Message Terkirim
                                                                                     │
                                                                                     ▼
                                                                  [ Interaksi Chat & Transaksi ]
```

---

## 8. Rencana Rilis Mendatang (Future Releases)

Untuk pengembangan tahap berikutnya setelah peluncuran landing page versi awal:
1.  **Kalkulator Bata Merah**: Fitur interaktif di mana pengguna dapat memasukkan dimensi panjang & tinggi dinding rumah mereka, kemudian sistem menghitung estimasi jumlah batu bata merah yang dibutuhkan beserta perkiraan harganya.
2.  **Sistem Daftar Harga Dinamis**: Integrasi tabel harga yang diperbarui secara *real-time* berdasarkan fluktuasi biaya produksi dan biaya logistik per wilayah.
3.  **Portofolio Proyek Interaktif**: Halaman galeri khusus yang menampilkan foto-foto bangunan/proyek skala besar yang telah selesai dibangun menggunakan bata merah BAMEDAN.

---

## 9. Kriteria Penerimaan (Acceptance Criteria)

1.  **Kompatibilitas WhatsApp**: Tombol CTA (di Hero, Galeri, dan Sticky Button) harus berhasil membuka aplikasi WhatsApp (atau WhatsApp Web di desktop) dengan nomor tujuan `6285784811125` dan memuat teks pesan pembuka otomatis.
2.  **Konfigurasi Data Sosial**: Statistik Instagram (jumlah post, pengikut, diikuti) dan nama akun followers harus disimpan secara terpisah dalam file konfigurasi terstruktur (misalnya file JSON atau modul JS) agar mudah diperbarui sewaktu-waktu oleh admin non-teknis.
3.  **Tampilan Visual Responsif**: Situs web harus tampil proporsional tanpa ada teks yang terpotong atau tumpang tindih pada rentang lebar layar 320px hingga 1920px.
4.  **Sticky CTA Button**: Tombol melayang WhatsApp di perangkat mobile hanya muncul setelah pengguna melakukan scroll melewati Hero Section (atau setelah 400px scroll) untuk menjaga kerapian visual awal.
5.  **Aksesibilitas & Kepatuhan Warna**: Kontras teks berwarna merah tua atau merah terang di atas latar belakang abu-abu terang/putih harus memenuhi standar WCAG AA (rasio kontras minimal 4.5:1) agar nyaman dibaca.
6.  **Instagram Link**: Tautan pada logo/username Instagram `@bamedan33` harus mengarah ke profil Instagram yang benar dan terbuka di tab peramban baru (`target="_blank"`).

---

## 10. Metrik Keberhasilan (KPI) & Estimasi Pengerjaan

### Metrik Keberhasilan (Target 3 Bulan Pertama)
*   **Tingkat Konversi**: Minimal 30% pengunjung unik menekan salah satu tombol CTA WhatsApp.
*   **Waktu Kunjungan (Dwell Time)**: Rata-rata waktu yang dihabiskan pengunjung di landing page lebih dari 45 detik.
*   **Laju Pantulan (Bounce Rate)**: Di bawah 60%.
*   **Performa Kecepatan**: Skor di atas 90 pada pengujian performa seluler Google PageSpeed Insights.

### Estimasi Garis Waktu Pengerjaan (Total: 3–4 Hari Kerja)
*   **Hari 1: Perencanaan & Wireframing UI**
    *   Pembuatan tata letak visual dasar terinspirasi dari gaya kartu premium dan kombinasi tipografi elegan.
    *   Penyusunan aset visual (kompresi gambar bata merah, ikon SVG merah bata).
*   **Hari 2: Pengembangan Frontend (HTML, CSS, JS)**
    *   Pengkodean struktur halaman semantik, sistem tata letak grid dan flexbox.
    *   Penerapan gaya desain (glassmorphism, navigasi melayang, tumpukan avatar pengikut).
    *   Penyusunan kode JavaScript untuk interaksi ringan dan tombol WA melayang.
*   **Hari 3: Integrasi Data & SEO**
    *   Pemisahan data konfigurasi sosial ke dalam file eksternal (JSON).
    *   Penerapan metadata SEO lengkap dan tag skema JSON-LD untuk LocalBusiness.
*   **Hari 4: Pengujian, Optimasi, & Peluncuran**
    *   Pengujian lintas browser (Chrome, Safari, Firefox, Edge) dan responsivitas seluler.
    *   Pengoptimalan performa (minifikasi CSS/JS, optimasi ukuran gambar).
    *   Deployment ke platform hosting.
