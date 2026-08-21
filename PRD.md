# Product Requirements Document (PRD)
## Landing Page BAMEDAN – Bata Merah Tiudan

---

## 1. Ringkasan Produk

| **Aspek** | **Detail** |
|-----------|-------------|
| **Nama Proyek** | Landing Page BAMEDAN – Bata Merah Tiudan |
| **Merek** | BAMEDAN (Bata Merah Tiudan - Instagram: `@bamedan33`) |
| **Slogan** | *"Dibuat dari Tanah, Tumbuh dari Inovasi."* |
| **Lokasi Produksi** | Tiudan, Kecamatan Gondang, Kabupaten Tulungagung, Jawa Timur |
| **Warna Utama** | Terakota Bata Asli (#842617), Aksen Oranye Hangat (#C4502E), Beige Pasir/Krem (#FAF6F0), Charcoal (#1F1A17) |
| **Tujuan Utama** | Menampilkan profil usaha, inovasi pembakaran menggunakan sekam dan abu, katalog produk, proses produksi, galeri otentik, dan konversi pemesanan langsung via WhatsApp |
| **Target Pengguna** | Kontraktor proyek, pengembang perumahan, mandor, tukang bangunan, dan masyarakat umum yang membutuhkan bata merah berkualitas |

---

## 2. Latar Belakang & Narasi Bisnis

### Latar Belakang
BAMEDAN merupakan usaha produksi Bata Merah Tiudan yang berlokasi di desa sentra pengrajin bata: **Tiudan, Gondang, Tulungagung**. Usaha ini memproduksi bata merah dengan bahan dasar tanah liat berkualitas tinggi yang dipadukan dengan inovasi teknik pembakaran memanfaatkan abu limbah dan sekam padi. 

### Karakteristik & Nilai Unggulan
1. **Produksi Lokal Otentik**: Dibuat langsung di sentra bata merah Tiudan, Tulungagung dengan tenaga pengrajin berpengalaman.
2. **Berbasis Tanah Liat Pilihan**: Menggunakan tanah liat bertekstur padat dan bebas kerikil untuk kekuatan tekan optimal.
3. **Inovasi Pembakaran Ramah Sekitar**: Pemanfaatan abu limbah dan sekam padi menghasilkan panas stabil dan merata pada tungku pembakaran.
4. **Fokus pada Satu Produk Utama**: Dedikasi spesialis pada produksi bata merah press dan bakar berkualitas.

---

## 3. Arsitektur Struktur Halaman (*Single Page Layout*)

Halaman landing page dirancang terstruktur sesuai hierarki visual berikut:

```mermaid
graph TD
    Nav[Header & Navbar: Logo, Menu, Tombol Tanya Harga] --> Hero[Hero Section: Headline, Slogan, CTA WhatsApp, Foto Hero & Floating Badge]
    Hero --> About[Lebih Dari Sekadar Bata Merah: Deskripsi & 3 Kartu Bahan/Inovasi + Foto Workshop]
    About --> Why[Kenapa Memilih BAMEDAN?: 4 Poin Keunggulan Bernomor 01-04]
    Why --> Product[Produk Showcase & Kotak Pemesanan Cepat: Spesifikasi Bata & Checklist Keunggulan]
    Product --> Process[Dari Tanah Menjadi Bata: 6 Langkah Proses Produksi Berfoto]
    Process --> Innovation[Inovasi Dari Bahan Di Sekitar: Diagram Alur Proses & Sekam/Abu di Background Gelap]
    Innovation --> Gallery[Di Balik Produksi BAMEDAN: Grid 10 Foto Galeri Lapangan]
    Gallery --> OrderMap[Diproduksi di Tiudan & Cara Pemesanan: Peta Interaktif & 3 Langkah Order]
    OrderMap --> Banner[Banner CTA Lebar: Bangun dengan Bata Merah Tiudan]
    Banner --> Footer[Footer: Informasi Kontak, Jam Operasional, dan Hak Cipta]
```

### Rincian Bagian / Komponen:

1. **Header / Navbar**:
   - Logo merek: Ikon bata terakota + teks `BAMEDAN` dan subteks `BATA MERAH TIUDAN`.
   - Menu navigasi: `Beranda`, `Tentang Kami`, `Produk`, `Proses Produksi`, `Galeri`, `Pemesanan`.
   - Tombol CTA header: `Tanya Harga` (Menghubungkan langsung ke WhatsApp).

2. **Hero Section**:
   - Judul utama: **BATA MERAH TIUDAN**
   - Subjudul skrip/kursif: *"Dibuat dari Tanah, Tumbuh dari Inovasi."*
   - Narasi pengantar tentang produksi Tiudan, Gondang, Tulungagung.
   - Tombol aksi ganda: `Tanya Harga via WhatsApp` (Utama) dan `Lihat Proses Produksi ↓` (Sekunder).
   - Visual kanan: Foto tumpukan bata merah matang dengan kartu melayang *"PRODUK UTAMA - Bata Merah - 📍 Tiudan, Gondang, Tulungagung"*.

3. **Section: Lebih Dari Sekadar Bata Merah**:
   - Penjelasan komprehensif profil BAMEDAN.
   - 3 kartu fitur mini:
     - 🟤 **Bahan Tanah Liat**: Bahan utama dalam proses pembuatan bata merah.
     - 🌾 **Pemanfaatan Sekam**: Sekam padi dimanfaatkan dalam proses pembakaran bata.
     - 🔥 **Inovasi Pembakaran**: Penggunaan campuran abu dan sekam menjadi bagian dari inovasi proses produksi.
   - Visual bengkel/lio bata tradisional Tiudan.

4. **Section: Kenapa Memilih BAMEDAN?**:
   - 4 kartu keunggulan bernomor:
     - `01` **Produksi Lokal** (Diproduksi langsung di Tiudan, Gondang, Tulungagung)
     - `02` **Berbasis Tanah Liat** (Menggunakan tanah liat sebagai bahan utama pembuatan bata)
     - `03` **Ada Inovasi di Balik Produksi** (Pemanfaatan abu campuran dan sekam padi)
     - `04` **Fokus pada Bata Merah** (Fokus spesialis pada satu produk utama)

5. **Section: Produk BAMEDAN & Kotak Pemesanan**:
   - **Kartu Kiri (Warna Terakota Merah)**: Menampilkan foto produk bata bertumpuk, label *PRODUK BAMEDAN - BATA MERAH*, dan kartu spesifikasi (*Bahan utama: Tanah liat*, *Proses: Pembentukan → Pengeringan → Pembakaran*, *Lokasi: Tiudan, Gondang, Tulungagung*).
   - **Kartu Kanan (Warna Krem Bersih)**: Judul *Butuh Bata Merah?*, tombol pesan WA, 4 checklist kepuasan (*Respon cepat, Harga bersaing, Pengiriman aman, Siap melayani Anda*), dan foto palet bata tersusun rapi.

6. **Section: Dari Tanah Menjadi Bata (Proses Produksi)**:
   - 6 kartu tahapan produksi berfoto:
     - `01` **Persiapan Tanah**: Pemilihan tanah liat terbaik.
     - `02` **Pembentukan Bata**: Pencetakan bata dengan dimensi presisi.
     - `03` **Pengeringan**: Penjemuran alami di bawah sinar matahari.
     - `04` **Persiapan Pembakaran**: Penataan bata mentah di dalam tungku.
     - `05` **Pembakaran**: Pembakaran suhu tinggi dengan sekam dan abu.
     - `06` **Bata Siap Digunakan**: Bata matang berkualitas siap didistribusikan.

7. **Section: Inovasi Dari Bahan Di Sekitar**:
   - Background gelap elegan (*Charcoal Brown*).
   - Diagram alur proses interaktif:
     - Alur utama: `Tanah Liat` ➔ `Pembentukan` ➔ `Pengeringan` ➔ `Pembakaran` ➔ `Bata Merah`.
     - Input bahan bakar: `Sekam Padi` & `Abu` yang bermuara ke tahap `Pembakaran`.

8. **Section: Di Balik Produksi BAMEDAN (Galeri)**:
   - Grid 10 foto dokumentasi lapangan (olahan tanah, pencetakan, penjemuran, tungku api, armada pengiriman, pengrajin).
   - Tombol pil *Lihat Galeri Lengkap*.

9. **Section: Diproduksi di Tiudan & Cara Pemesanan**:
   - **Kiri**: Alamat lengkap Tiudan, Gondang, Tulungagung + integrasi peta interaktif Leaflet.js dengan pin marker terakota.
   - **Kanan**: 3 langkah cara pemesanan (`01` Hubungi Kami, `02` Sampaikan Kebutuhan, `03` Konfirmasi Pesanan) + Tombol lebar *Pesan Bata Sekarang via WhatsApp*.

10. **CTA Banner & Footer**:
    - Banner penuh warna merah bata: *Bangun dengan Bata Merah Tiudan* + Tombol *Tanya Harga via WhatsApp*.
    - Footer lengkap: Logo merek, Menu navigasi, Nomor WhatsApp (0857-8481-1125), Jam operasional (07:00 - 17:00 WIB), dan Copyright.

---

## 4. Persyaratan Teknis & Kinerja

- **Performa Ringan & Cepat**: Menggunakan Vanilla HTML5, CSS3, dan JavaScript murni tanpa ketergantungan framework berat.
- **Responsif**: Tampilan sempurna pada semua ukuran layar mulai dari ponsel (360px), tablet (768px), hingga monitor desktop (1920px).
- **SEO Teroptimasi**: Meta tags lengkap (Title, Description, Open Graph, Twitter Cards) yang menyasar kata kunci *Bata Merah Tiudan* dan *Tulungagung*.
- **Konfigurasi Terpusat**: File `config.json` untuk memudahkan perubahan nomor WhatsApp, jam operasional, dan pesan sapaan secara dinamis.
