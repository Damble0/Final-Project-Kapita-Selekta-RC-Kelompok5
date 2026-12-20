# User Guide Web Arsip Materi Tambahan — SDN 5 Way Galih

Dokumentasi penggunaan bagi Guru, Siswa (Kelas 1–6), dan Pengelola Sekolah.\
Dikembangkan oleh mahasiswa Program Studi Teknik Informatika, Institut Teknologi Sumatera (ITERA) untuk mendukung SDGs Desa 4.1.1.

## 1. Gambaran Umum

**Arsip Materi Tambahan SDN 5 Way Galih** adalah website arsip digital untuk menyimpan dan membagikan materi pendukung serta bahan bacaan tambahan (bukan pengganti buku paket utama). Website ini membantu guru mengunggah dan merapikan materi secara terpusat, sementara siswa dapat membaca atau mengunduh materi tersebut secara mandiri di luar jam sekolah melalui ponsel pintar, tablet, maupun komputer.

* **Guru:** mengunggah berkas materi (PDF/PPT), mengisi detail kelas dan mata pelajaran, mengatur izin unduh untuk siswa, serta mengelola daftar unggahan pada tabel *Materi Saya* (`/guru`).
* **Siswa (Kelas 1–6):** menelusuri katalog materi berdasarkan kelas, membuka pratinjau interaktif dokumen/slide/Canva, memberi rating bintang 1–5, dan mengunduh berkas apabila diizinkan guru (`/materi/[id]`).

Tautan website: https://arsipakademik-five.vercel.app\
Halaman Dashboard Guru: https://arsipakademik-five.vercel.app/guru\
Kode sumber repositori (versi demo): https://github.com/naa-30/Website-arsip-kapita-selekta

## 2. Akses Website dan Akun Demo

Website dapat diakses langsung melalui peramban di alamat https://arsipakademik-five.vercel.app (Dashboard Guru: https://arsipakademik-five.vercel.app/guru). Pengguna perlu masuk melalui halaman `/masuk` untuk membuka fitur pengelolaan guru maupun halaman detail materi siswa.

| Peran | Login ID / NIS / NIP | Kata Sandi | Halaman Utama |
| :--- | :--- | :--- | :--- |
| Guru | `guru4` | `demo1234` | `/guru` (Dashboard Guru) |
| Siswa | `siswa001` | `demo1234` | `/` dan `/materi/[id]` |

> **Mode Demo:** Di bagian atas halaman tersedia bilah bantu **Mode Demo** untuk berpindah peran 1-klik (Guru, Siswa, atau Tamu) serta tombol untuk mengembalikan data demo ke kondisi awal (6 contoh materi).

### Langkah Masuk ke Sistem

1. Buka halaman Masuk (`/masuk`) melalui tombol pada navigasi atas atau saat menekan materi yang masih terkunci (*"Masuk untuk membuka"*).
2. Pilih tab peran yang sesuai: **Siswa** atau **Guru**.
3. Masukkan Login ID dan kata sandi sesuai tabel di atas (atau gunakan tombol akun demo 1-klik pada mode uji coba), lalu tekan tombol masuk.

## 3. Panduan Penggunaan untuk Guru

Setelah masuk sebagai guru, sistem membuka halaman **Dashboard Guru** (`/guru`). Di halaman ini guru dapat mengunggah materi baru dan melihat daftar materi yang sudah diterbitkan.

### Langkah Mengunggah dan Menerbitkan Materi

1. Seret atau pilih berkas materi pada area unggah (*"Seret berkas ke sini"*), lalu tunggu sampai indikator progres unggahan selesai.
2. Lengkapi formulir penerbitan materi: **Judul**, **Deskripsi singkat**, **Mata pelajaran**, **Kelas** (1–6), dan **Jenis berkas** (`PDF` atau `PPT`).
3. Atur saklar izin unduh siswa (**Boleh diunduh siswa**). Aktifkan jika berkas boleh disimpan siswa ke perangkat masing-masing, atau nonaktifkan bila materi hanya untuk dibaca langsung di web.
4. Terbitkan materi, lalu pastikan judul tersebut muncul pada tabel **Materi Saya**. Materi yang diterbitkan otomatis tersinkronisasi ke katalog publik pada halaman beranda (`/`).

## 4. Panduan Penggunaan untuk Siswa

Siswa dapat membuka materi tambahan dari perangkat pribadi melalui halaman beranda (`/`) dan halaman akses materi (`/materi/[id]`).

### Langkah Membaca dan Mengunduh Materi

1. Buka halaman beranda (`/`) untuk melihat bagian *Unggahan Terbaru* serta katalog materi **Kelas 1–6**. Gunakan filter kelas untuk mempermudah pencarian.
2. Pilih kartu materi yang diinginkan (berlabel `PDF`, `PPT`, atau `Canvas`) untuk membuka halaman `/materi/[id]`.
3. Baca isi materi melalui fitur **Pratinjau Interaktif** dokumen/slide/Canva. Gunakan tombol panah untuk berpindah halaman.
4. Berikan penilaian materi dengan memilih rating bintang 1–5.
5. Tekan tombol unduh apabila aktif (ditandai efek konfeti saat mengunduh). Jika tombol terkunci dengan keterangan *"Unduhan Dilarang Guru"*, materi hanya dapat dibaca melalui pratinjau di layar.

Status pembukaan maupun pengunduhan materi oleh siswa dicatat secara otomatis pada bagian **Riwayat Akses**.

## 5. Bantuan dan Narahubung

Jika mengalami kendala saat masuk, mengunggah berkas, atau membuka materi, klik kartu **Butuh Bantuan? (Contact Person)** pada website untuk membuka kontak WhatsApp dan email admin sekolah.

* **Narahubung SDN 5 Way Galih:** Septriani (0896-1874-2676) dan Nanda (0858-3214-4146).
* **Alamat Mitra:** SDN 5 Way Galih, Desa Way Galih, Kecamatan Tanjung Bintang, Kabupaten Lampung Selatan, Provinsi Lampung.

## 6. Panduan Teknis Pengelola / Admin

Bagian ini menjelaskan cara menjalankan proyek di komputer lokal dan menghubungkannya ke basis data **Supabase (PostgreSQL)**.

### Menjalankan secara Lokal

1. Unduh atau buka folder proyek repositori `Website-arsip-kapita-selekta`.
2. Jalankan perintah `npm run dev` di terminal.
3. Buka peramban dan akses alamat `http://localhost:3000`.

### Konfigurasi Supabase

1. Isi variabel lingkungan berikut pada berkas `.env.local`:
   * `NEXT_PUBLIC_SUPABASE_URL`
   * `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
2. Jalankan `supabase/schema.sql` dan `supabase/seed.sql` pada *Supabase SQL Editor* untuk membuat skema tabel dan data awal.
3. Untuk keperluan uji coba/demo saja, tersedia berkas `supabase/demo-migration.sql`.

> **Catatan Keamanan:** Skrip `supabase/demo-migration.sql` sengaja membuka akses baca/tulis publik khusus demo. Jangan gunakan skrip tersebut untuk data produksi siswa. Pada lingkungan produksi, aktifkan autentikasi Supabase dan kebijakan *Row Level Security* (RLS) per pengguna sesuai `supabase/schema.sql`.