# Digitalisasi Arsip Materi Pembelajaran Berbasis Web untuk Mendukung Kemandirian Belajar Siswa di SDN 5 Way Galih

## Tautan Utama

* **Artikel Ilmiah (Academia.edu):** [Digitalisasi Arsip Materi Pembelajaran Berbasis Web untuk Mendukung Kemandirian Belajar Siswa di SDN 5 Way Galih](https://www.academia.edu/184444316/Digitalisasi_Arsip_Materi_Pembelajaran_Berbasis_Web_untuk_Mendukung_Kemandirian_Belajar_Siswa_di_SDN_5_Way_Galih)
* **Website Aktif (Vercel):** [https://arsipakademik-five.vercel.app](https://www.google.com/search?q=https%3A%2F%2Farsipakademik-five.vercel.app)
* **Dashboard Guru:** <https://arsipakademik-five.vercel.app/guru>
* **Repositori Kode Sumber (GitHub):** <https://github.com/naa-30/Website-arsip-kapita-selekta>

## Penjelasan Singkat Artikel

Artikel ilmiah ini mendokumentasikan kegiatan pengabdian masyarakat berbasis proyek **SDGs Desa** oleh mahasiswa Program Studi Teknik Informatika, Institut Teknologi Sumatera (ITERA), Kelompok 5, pada Mata Kuliah Kapita Selekta Informatika (IF25-41031). Mitra kegiatan adalah **SDN 5 Way Galih**, Desa Way Galih, Kecamatan Tanjung Bintang, Kabupaten Lampung Selatan, Provinsi Lampung.

### Latar Belakang dan Tujuan

Sebelum kegiatan dilaksanakan, SDN 5 Way Galih belum memiliki arsip materi pembelajaran secara digital dan proses belajar masih bertumpu pada buku cetak di dalam kelas. Meskipun sudah tersedia TV/papan interaktif, guru menilai masih diperlukan materi bacaan tambahan yang menyatukan berbagai sumber belajar agar siswa dapat belajar mandiri di luar jam sekolah. Kegiatan ini mendukung pencapaian **SDGs Desa Tujuan 4 indikator 4.1.1** (tingkat penyelesaian pendidikan jenjang SD/sederajat).

### Metode dan Teknologi

Berdasarkan observasi lapangan dan wawancara dengan guru pada 28 September 2026, tim merancang dan mengembangkan website **Arsip Materi Tambahan SDN 5 Way Galih** selama Oktober–November 2026 menggunakan:

* **Frontend:** Next.js (App Router), TypeScript (98,4%), Tailwind CSS, dan Lucide Icons.
* **Backend & Penyimpanan:** Supabase (PostgreSQL) dengan dukungan aturan keamanan *Row Level Security* (RLS) serta *bucket* penyimpanan berkas, dilengkapi *service layer* lokal untuk mode demonstrasi.

### Fitur Utama yang Dibahas

* **Beranda dan Katalog Materi Kelas 1–6 (`/`):** filter tingkat kelas dan label jenis berkas (`PDF`, `PPT`, `Canvas`).
* **Autentikasi Dua Peran (`/masuk`):** akses terpisah untuk Guru dan Siswa (dilengkapi *Mode Demo* 1-klik untuk uji coba).
* **Dashboard Guru (`/guru`):** unggah berkas *drag-and-drop*, formulir metadata materi, pengaturan izin unduh siswa, dan tabel *Materi Saya*.
* **Halaman Akses Materi Siswa (`/materi/[id]`):** pratinjau interaktif dokumen/slide/Canva, rating bintang 1–5, unduh bersyarat sesuai izin guru, dan riwayat akses.
* **Bantuan Admin Sekolah (`ContactModal`):** informasi narahubung WhatsApp dan email admin sekolah.

### Tim Penulis

1. Muhammad Nabeel Altaf (124140110) — *Project Manager*
2. Mohamad Rifky Putra (124140074) — *UI/UX Designer*
3. Ilham Yahya (124140194) — *Frontend Developer*
4. Edgar Yohanes (124140187) — *Backend Developer*
5. Rifqi Maalik Putra Afrian (124140200) — *Backend Developer*

## Daftar Pustaka

1. Kementerian Desa, Pembangunan Daerah Tertinggal, dan Transmigrasi Republik Indonesia, *Peraturan Menteri Desa, Pembangunan Daerah Tertinggal, dan Transmigrasi Nomor 21 Tahun 2020 tentang Pedoman Umum Pembangunan Desa dan Pemberdayaan Masyarakat Desa*, 2020.
2. Kementerian Perencanaan Pembangunan Nasional/Badan Perencanaan Pembangunan Nasional (Bappenas), “Metadata SDGs Indonesia.” \[Online\]. Tersedia: <https://sdgs.bappenas.go.id/metadata-sdgs>
3. I. P. Sari, “Rancang Bangun Sistem Informasi Pengelolaan Arsip Materi Ajar Berbasis Web untuk Guru MAS Darul Falah,” *Wahana*, vol. 2, no. 2, Des. 2023. DOI: <https://doi.org/10.56211/wahana.v2i2.468>
4. N. H. Kamila, T. Prasetyo, dan I. Muhdiyati, “Pengembangan Media Pembelajaran Berbasis Website Menggunakan Google Sites Materi Siklus Hidup Hewan Kelas IV di SD Negeri No.178491 Pintu Pohan,” *Jurnal Pengajaran Sekolah Dasar*, vol. 2, no. 2, hlm. 133–144, 2023. DOI: <https://doi.org/10.56855/jpsd.v2i2.782>
5. R. Saputra, Y. N. Diandita, dan H. M. Zulfiati, “Pengembangan Media Pembelajaran Berbasis Web Google Sites Pada Pembelajaran Ips Sekolah Dasar,” *Didaktik: Jurnal Ilmiah PGSD STKIP Subang*, vol. 9, no. 2, hlm. 3327–3338, 2023. DOI: <https://doi.org/10.36989/didaktik.v9i2.962>
6. M. N. Altaf, M. R. Putra, E. Yohanes, I. Yahya, dan R. M. P. Afrian, “Website Arsip Materi Tambahan SDN 5 Way Galih (Demo),” Repositori GitHub, 2026. \[Online\]. Tersedia: <https://github.com/naa-30/Website-arsip-kapita-selekta>