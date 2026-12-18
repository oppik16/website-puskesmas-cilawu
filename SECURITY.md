# Panduan Keamanan & Deployment — Website UPT Puskesmas Cilawu

Website ini dirancang dengan pendekatan **Security-by-Design** untuk instansi pelayanan kesehatan pemerintah.

## 1. Lapisan Keamanan yang Sudah Diterapkan

| Lapisan | Implementasi | Perlindungan Terhadap |
| :--- | :--- | :--- |
| **Arsitektur Statis Murni** | Tanpa database publik, tanpa PHP/CMS rentan (seperti plugin kadaluarsa), tanpa halaman login admin terbuka | SQL Injection, Remote Code Execution (RCE), defacement via celah CMS/brute-force admin |
| **Strict Content-Security-Policy (CSP)** | `default-src 'self'; script-src 'self'` — nol *inline script* & nol *inline event handler* | Cross-Site Scripting (XSS) & injeksi skrip berbahaya |
| **Safe DOM Rendering** | Seluruh pembaruan tampilan menggunakan `textContent` / `createElement` (tanpa `innerHTML`) | DOM-based XSS |
| **Hardened Form (`security.js`)** | Sanitasi input, validasi nomor HP Indonesia, *honeypot* anti-bot, *rate-limit cooldown*, deteksi otomatis angka 16 digit (NIK) sesuai UU PDP, dan pembuatan kode tiket acak via `crypto.getRandomValues` | Spam bot, injeksi karakter berbahaya, kebocoran NIK pasien |
| **HTTP Security Headers** | Lengkap untuk **Cloudflare Pages** (`_headers`), **Netlify** (`netlify.toml`), dan **Apache/cPanel Pemda** (`.htaccess`): HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Permissions-Policy`, `COOP/CORP` | Clickjacking, MIME sniffing, downgrade HTTP, kebocoran referrer |
| **Privasi Media & Pelacakan** | Seluruh foto sudah dibersihkan dari metadata EXIF/GPS & bebas cookie pelacak pihak ketiga | Kebocoran lokasi/perangkat internal & pelanggaran privasi |
| **RFC 9116 `security.txt`** | Tersedia di `/.well-known/security.txt` | Standar pelaporan kerentanan (CSIRT / BSSN / Diskominfo) |

---

## 2. Cara Pratinjau Lokal (Komputer Sendiri)
Anda cukup membuka file `index.html` di browser (Chrome/Edge), atau jalankan server lokal ringan agar seluruh jalur relatif & fitur berjalan identik dengan produksi:

```powershell
cd "Website Puskesmas Cilawu"
python -m http.server 8080
```
Lalu buka `http://localhost:8080` di browser.

---

## 3. Opsi Deployment Produksi yang Disarankan
1. **Server Pemda (`pkm-cilawu.garutkab.go.id` / cPanel Apache)**:
   - Upload seluruh isi folder `Website Puskesmas Cilawu` ke `public_html/` (pastikan file tersembunyi `.htaccess` dan folder `.well-known/` ikut terunggah).
   - Pastikan sertifikat **HTTPS / SSL** aktif dan `mod_headers` + `mod_rewrite` aktif di Apache.
2. **Cloudflare Pages (Gratis + Proteksi DDoS & WAF otomatis)**:
   - Hubungkan folder/repositori ke Cloudflare Pages (file `_headers` langsung aktif otomatis).
   - Aktifkan **Always Use HTTPS**, **Automatic HTTPS Rewrites**, dan **Bot Fight Mode** di dashboard Cloudflare.
3. **Netlify**:
   - Drag & drop folder `Website Puskesmas Cilawu` ke Netlify (file `netlify.toml` & `_headers` otomatis menerapkan seluruh header keamanan).

---

## 4. Rekomendasi Pemeliharaan Berkala (Tim IT Puskesmas)
- **Perbarui `Expires` di `.well-known/security.txt`** setiap tahun sekali.
- **Jangan unggah data pasien/rekam medis** ke folder website publik.
- **Uji skor header keamanan** setelah online menggunakan [securityheaders.com](https://securityheaders.com/) (target nilai **A / A+**).
- Saat menambah foto baru ke `assets/img/`, pastikan metadata EXIF sudah dihapus terlebih dahulu dan ukuran file dikompres (< 250 KB) agar website tetap cepat di jaringan seluler warga Cilawu.
