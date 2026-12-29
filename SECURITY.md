# Security Policy

## Supported Versions

Repository ini adalah template dan kumpulan dokumentasi workflow AI video generator/editor. Dukungan perbaikan keamanan diberikan pada versi terbaru di branch utama.

| Version | Supported |
| ------- | --------- |
| Latest (`main`) | :white_check_mark: |
| Versi/commit lama | :x: |

## Reporting a Vulnerability

Jika Anda menemukan kerentanan keamanan, kebocoran kredensial, atau konten/tautan berbahaya di dalam repository ini, **jangan** melaporkannya melalui Issue publik.

Silakan laporkan secara privat melalui salah satu saluran berikut:

1. **GitHub Security Advisories** (direkomendasikan):
   Gunakan tab **Security → Report a vulnerability** pada halaman repository [amirisback/template-ai-video-generator](https://github.com/amirisback/template-ai-video-generator/security).
2. **Email**:
   Kirim laporan ke [amirisback.dev@gmail.com](mailto:amirisback.dev@gmail.com) dengan subjek `[SECURITY] template-ai-video-generator`.

### Informasi yang Perlu Disertakan

- Deskripsi singkat masalah dan dampaknya
- Lokasi file, script, atau tautan yang terdampak
- Langkah reproduksi (bila ada)
- Saran mitigasi atau perbaikan (opsional)

### Ekspektasi Respons

- Konfirmasi penerimaan laporan dalam **3 hari kerja**
- Evaluasi awal dan pembaruan status dalam **7 hari kerja**
- Perbaikan atau pencabutan konten bermasalah sesuai tingkat keparahan

## Praktik Keamanan bagi Pengguna Template

Saat menggunakan template ini untuk proyek Anda sendiri, perhatikan hal berikut:

- **API Key & Kredensial:** Simpan semua token/API key (seperti ElevenLabs, Gemini, atau layanan pihak ketiga lain) di file `.env` yang tidak di-commit ke Git. Pastikan Anda tidak menampilkannya di screenshot, log, atau prompt publik.
- **Tinjau Command Sebelum Dijalankan:** Sebelum menjalankan script atau instalasi skill pihak ketiga (mis. `npx skills add ...`), periksa sumber repository dan perintah yang akan dieksekusi oleh coding agent.
- **Privasi Media:** Jangan mengunggah footage, suara, atau referensi wajah/data pribadi ke repository publik tanpa izin pemilik haknya.
- **Kepatuhan Lisensi & Kebijakan Platform:** Perhatikan syarat lisensi serta kebijakan penggunaan dari setiap tool pihak ketiga (Remotion, FFmpeg, Whisper, Google Flow, dan lainnya) yang digunakan dalam alur produksi Anda.
