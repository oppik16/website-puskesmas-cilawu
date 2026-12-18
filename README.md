# Website Resmi UPT Puskesmas Cilawu — Kabupaten Garut

Portal informasi publik statis modern untuk **UPT Puskesmas Cilawu** (Dinas Kesehatan Kabupaten Garut), dirancang responsif (*mobile-first*) dan mengutamakan standar keamanan web (*Security-by-Design*).

## Fitur Utama
- **Status Layanan Real-Time (WIB)**: Indikator UGD & Persalinan 24 Jam serta status otomatis Loket Rawat Jalan.
- **Integrasi Layanan Primer (ILP Klaster 1–5)**: Tab interaktif untuk Manajemen, Ibu & Anak, Dewasa & Lansia, Penyakit Menular, dan Lintas Klaster.
- **Jadwal Poli, Alur Pendaftaran & Transparansi BPJS**: Dilengkapi filter jenis layanan dan syarat berkas kunjungan.
- **Maklumat Pelayanan & Zona Integritas (WBK/WBBM)**: Komitmen pelayanan bersih serta tautan SP4N-LAPOR!.
- **Galeri Kegiatan & Lightbox Aksesibel**: Dokumentasi resmi kegiatan Puskesmas dengan gambar bebas metadata EXIF/GPS.
- **Pengaduan Masyarakat & Survei Kepuasan (IKM)**: Validasi input anti-XSS, *honeypot* anti-bot, *rate-limit cooldown*, deteksi 16 digit NIK sesuai prinsip UU PDP, dan pembuatan kode tiket acak (CSPRNG).

## Keamanan
Detail lengkap arsitektur keamanan, *Content-Security-Policy (CSP)*, dan panduan *deployment* tersedia di [SECURITY.md](./SECURITY.md).

## Deployment Cepat
- **Netlify**: Hubungkan repositori ini ke Netlify (`netlify.toml` & `_headers` otomatis aktif).
- **Cloudflare Pages**: Hubungkan repositori ini ke Cloudflare Pages (`_headers` otomatis aktif).
- **GitHub Pages**: Aktifkan melalui *Settings → Pages → Deploy from a branch (`main` / `/ (root)`)*.
- **Server Pemda / Apache cPanel**: Unggah seluruh berkas termasuk `.htaccess` dan `.well-known/security.txt`.

---
**UPT Puskesmas Cilawu** — *Melayani dengan PASTI (Profesional • Amanah • Sigap • Tanggung Jawab • Inovatif)*  
📍 Jl. Raya Garut–Tasik KM.08, Cilawu, Kabupaten Garut, Jawa Barat 44181  
🌐 [pkm-cilawu.garutkab.go.id](https://pkm-cilawu.garutkab.go.id) • Instagram: [@puskesmas_cilawu](https://www.instagram.com/puskesmas_cilawu/)
