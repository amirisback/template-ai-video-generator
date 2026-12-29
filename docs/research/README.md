# Research dari Instagram

Dokumentasi hasil riset dari 9 post/reel Instagram seputar AI video editing, motion graphics, programmatic video, dan AI coding skills.

> **Catatan ekstraksi:** Seluruh 9 URL berhasil dibuka dan dibaca secara publik tanpa login. Isi caption ditulis verbatim sesuai yang terlihat di halaman, beserta teks visual yang terbaca di frame reel atau slide carousel.

## Daftar Sumber (9 Post)

| # | Akun | Tipe | Tanggal | Topik Utama | Tools / Stack Utama | File Detail |
|---|---|---|---|---|---|---|
| 1 | `@ngurahmayun_code` | Reel | 24 Okt 2026 | Bikin video & animasi dengan kode (React) | Remotion, ReactJS | [01-ngurahmayun_code-remotion.md](01-ngurahmayun_code-remotion.md) |
| 2 | `@dioosg` | Reel | 14 Okt 2026 | Foto produk ke video UGC/ads di Google Flow | Google Flow, `/ugcproducthook` | [02-dioosg-google-flow-ugc.md](02-dioosg-google-flow-ugc.md) |
| 3 | `@canwe.ai` | Reel | 19 Des 2026 | Free AI video editor tanpa timeline | Google Antigravity, HyperFrames, FFmpeg, Whisper, Edge TTS | [03-canwe.ai-antigravity-free-video-editor.md](03-canwe.ai-antigravity-free-video-editor.md) |
| 4 | `@nothing_4us` | Carousel (7 slide) | 15 Des 2026 | Koleksi "30 Antigravity Skills for 2027" (5 kategori, 40 card) | Google Antigravity, Claude Code, Remotion, FFmpeg, HyperFrames, dll. | [04-nothing_4us-30-antigravity-skills.md](04-nothing_4us-30-antigravity-skills.md) |
| 5 | `@modernaicoder` | Carousel (10 slide) | 15 Des 2026 | Panduan setup Google Antigravity jadi AI video editor | Google Antigravity, Node.js 22.19+, FFmpeg, HyperFrames, Remotion, video-use, ElevenLabs | [05-modernaicoder-antigravity-video-editor-setup.md](05-modernaicoder-antigravity-video-editor-setup.md) |
| 6 | `@itsdanar` | Reel | 11 Des 2026 | 7 repo GitHub gratis untuk workflow Claude Code & animasi | Claude Code, Remotion Skills, Last30days, Humanizer, Instagram Agent Skill, UI UX Pro Max, Ponytail, REA | [06-itsdanar-7-repo-github-claude-code.md](06-itsdanar-7-repo-github-claude-code.md) |
| 7 | `@reza_erfit` | Reel | 7 Des 2026 | Referensi library prompt motion graphics untuk Claude | Claude, Prompt Motion | [07-reza_erfit-prompt-motion.md](07-reza_erfit-prompt-motion.md) |
| 8 | `@argitendo` | Reel | 19 Nov 2026 | Skill 99 style animasi motion Claude | Claude, Lemo-Opuscar (Lemomo / LemoLab) | [08-argitendo-lemo-opuscar-claude-motion.md](08-argitendo-lemo-opuscar-claude-motion.md) |
| 9 | `@aditaputraa` | Reel | 25 Nov 2026 | Bikin motion graphic 3D cukup dengan Gemini | Gemini | [09-aditaputraa-gemini-3d-motion-graphic.md](09-aditaputraa-gemini-3d-motion-graphic.md) |

## Link Asli Instagram

- https://www.instagram.com/ngurahmayun_code/reel/De3zISrzf2a/
- https://www.instagram.com/dioosg/reel/DeeaHfLhfxA/
- https://www.instagram.com/p/DhIFXsWo00j/
- https://www.instagram.com/p/Dg-E4tOCPoU/
- https://www.instagram.com/p/Dg-EefsDfRc/
- https://www.instagram.com/p/Dg0H_k8yJNN/
- https://www.instagram.com/p/DgpRkGZNBeg/
- https://www.instagram.com/p/Df9IrGvzZAx/
- https://www.instagram.com/p/DgMkHviTHYS/

## Sintesis & Pola Utama

### 1. Stack AI Video Editor Populer (Tanpa Timeline)
Pola yang paling konsisten dari riset ini adalah menggabungkan coding agent (Google Antigravity / Claude Code) dengan tools open-source:
- **Orkestrator / Agent:** Google Antigravity (disebut di post #3, #4, #5), Claude Code (post #6, #7, #8), Gemini (post #9).
- **Rendering & Animasi Berbasis Kode:**
  - **Remotion** (`https://www.remotion.dev/`, `github.com/remotion-dev/remotion`, `remotion-dev/skills`) — disebut di post #1, #4, #5, #6.
  - **HyperFrames** (`heygen-com/hyperframes`, Apache-2.0) — disebut di post #3, #4, #5.
- **Cutting & Post-Processing Otomatis:**
  - **FFmpeg** — trim, cut, resize, export Reels/Shorts (post #3, #4, #5).
  - **video-use** (`browser-use/video-use`, MIT) — hapus jeda, filler words ("umm", "uh"), color grade, burn subtitles (post #4, #5). Butuh Python + ElevenLabs API key untuk transkripsi.
- **Captions & Voice-over Gratis:**
  - **Whisper** (OpenAI, MIT) — auto captions (post #3).
  - **edge-tts** (`rany2`) — unofficial client voice Microsoft Edge untuk voice-over (post #3).

### 2. Generasi Video Produk & Visual Motion
- **Google Flow** (post #2) — mengubah foto produk menjadi video UGC / unboxing / cinematic / product reveal / viral ads dengan slash command seperti `/ugcproducthook`.
- **Prompt Motion: AI Motion Graphics Prompts Library** (post #7) — website library prompt referensi motion graphics untuk Claude.
- **Lemo-Opuscar by Lemomo (LemoLab), CC BY 4.0** (post #8) — referensi/skill style animasi motion Claude.
- **Gemini 3D Motion Graphic** (post #9) — alternatif tanpa Claude Pro, Blender, atau After Effects.

### 3. Command Instalasi Skills yang Disebut (Post #5)
```bash
# HyperFrames (captions, titles, motion graphics dari HTML)
npx skills add heygen-com/hyperframes -a antigravity

# Remotion (opsional - scenes dalam React code)
npx skills add remotion-dev/skills -a antigravity

# video-use (hapus jeda, filler words, bad takes)
npx skills add browser-use/video-use -a antigravity
```

### 4. Repo Pendukung Konten & Coding (Post #6)
- `Remotion Skills`
- `Last30days` (riset tren 30 hari terakhir di Reddit, X, YouTube)
- `Humanizer` (hapus gaya tulisan AI dari naskah)
- `Instagram Agent Skill` (13 skill: hook, caption, DM, audit akun)
- `UI UX Pro Max` (warna, font, layout)
- `Ponytail` (kode hemat/minimalis)
- `REA` (`morluto/rea` — reverse engineer anything)

### 5. Catatan Relevansi untuk Repository Ini
Repository `template-ai-video-generator` sudah punya struktur folder `raw-footage/`, `references/`, dan `exports/` — pola ini persis sejalan dengan workflow di post #3 (`@canwe.ai`):
1. Taruh video mentah di `raw-footage/`
2. Taruh 2–3 reel referensi di `references/` lalu ekstrak menjadi style sheet / rule
3. Render hasil akhir ke `exports/`

> **Catatan keamanan & lisensi yang disebutkan di sumber:**
> - **Remotion** gratis untuk individu dan perusahaan hingga 3 karyawan; di atas itu perlu lisensi komersial (post #5).
> - **ElevenLabs API key** untuk `video-use` wajib disimpan di `.env`, jangan di-commit atau dibagikan di screenshot (post #5).
> - **edge-tts** adalah client tidak resmi untuk voice online Microsoft Edge (post #3).
> - **Google Antigravity** free Individual plan memiliki batas mingguan; selalu baca perintah sebelum menyetujuinya (post #3).
> - **CTA DM** pada post #2, #3, #4, #5, #8, #9 meminta follow + komentar keyword tertentu (`FLOW`, `GOOGLE`, `SKILLS`, `EDITOR`, `MOTION`, `MAU`) untuk mendapatkan link/panduan tambahan via DM.
