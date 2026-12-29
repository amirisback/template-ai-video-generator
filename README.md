# template-ai-video-generator

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![GitHub repo](https://img.shields.io/badge/GitHub-template--ai--video--generator-181717?logo=github)](https://github.com/amirisback/template-ai-video-generator)

Template repository untuk workflow pembuatan dan editing video berbasis AI — mencakup struktur aset produksi (`raw-footage`, `references`, `exports`), dokumentasi tutorial AI drama, serta kumpulan riset tools dan skills AI video editing.

## Struktur Direktori

```text
template-ai-video-generator/
├── exports/                                  # Output video hasil render akhir
├── raw-footage/                              # Footage mentah sebelum diproses/diedit
├── references/                               # Video/gambar referensi gaya & visual
├── research dari instagram/                  # Dokumentasi riset 9 post/reel AI video & skills
│   ├── README.md                             # Ringkasan & sintesis seluruh riset
│   └── 01..09-*.md                           # Catatan detail per sumber Instagram
├── tutorial/
│   └── drama/                                # Panduan pembuatan video pendek AI drama/series
│       ├── Tutorial Generate Video Ai Drama.txt
│       ├── dokumentasi-ai-drama-google-flow.html
│       └── assets/                           # Screenshot langkah demi langkah (01–15)
├── CODE_OF_CONDUCT.md                        # Kode etik komunitas
├── LICENSE                                   # Lisensi Apache 2.0
├── README.md                                 # Dokumentasi utama repository
└── SECURITY.md                               # Kebijakan keamanan & pelaporan kerentanan
```

## Alur Kerja (Workflow)

### 1. AI Video Editing (Tanpa Timeline)

Struktur folder template ini mengikuti alur editing video berbasis coding agent:

1. **Siapkan footage mentah:** Letakkan klip video mentah di folder [`raw-footage/`](raw-footage/).
2. **Tambahkan referensi:** Simpan 2–3 reel atau visual referensi di folder [`references/`](references/) sebagai acuan gaya, pacing, dan tipografi.
3. **Proses & render:** Gunakan coding agent (seperti Google Antigravity atau Claude Code) bersama tools seperti Remotion, HyperFrames, FFmpeg, Whisper, atau `video-use`.
4. **Simpan output:** Arahkan hasil render akhir ke folder [`exports/`](exports/).

### 2. Pembuatan Video AI Drama / Series

Panduan lengkap alur produksi drama pendek 30 detik (multi-episode) tersedia di:
- Ringkasan alur: [`tutorial/drama/Tutorial Generate Video Ai Drama.txt`](<tutorial/drama/Tutorial Generate Video Ai Drama.txt>)
- Dokumentasi visual (HTML + screenshot): [`tutorial/drama/dokumentasi-ai-drama-google-flow.html`](tutorial/drama/dokumentasi-ai-drama-google-flow.html)

Ringkasan tahapan:
1. Ideasi besar, sinopsis/premis, daftar karakter, latar lokasi, dan durasi per episode (disarankan menggunakan Gemini AI).
2. Penyusunan naskah penuh untuk seluruh episode (termasuk hook dan cliffhanger) agar cerita konsisten.
3. Breakdown naskah per episode → generate master reference karakter, lokasi, (opsional) detail item & keyframe.
4. Prompting script dengan hierarki **Episode → Scene → Shot**.
5. Generate video menggunakan **Google Flow** lalu gabungkan antar-shot via Scene Builder atau editor video pilihan.

## Riset & Stack Referensi

Dokumentasi lengkap hasil riset 9 post/reel Instagram tersedia di [`research dari instagram/README.md`](<research dari instagram/README.md>).

Ringkasan stack yang paling sering dibahas:
- **Orkestrator / Agent:** Google Antigravity, Claude Code, Gemini
- **Rendering & Motion berbasis kode:** Remotion, HyperFrames
- **Cutting & Post-processing:** FFmpeg, `video-use`
- **Auto-caption & Voice-over:** Whisper, `edge-tts`
- **Generasi Video & Referensi Motion:** Google Flow, Prompt Motion, Lemo-Opuscar

Contoh perintah instalasi skills yang tercatat pada riset:

```bash
# HyperFrames (captions, titles, motion graphics dari HTML)
npx skills add heygen-com/hyperframes -a antigravity

# Remotion (opsional - scenes dalam React code)
npx skills add remotion-dev/skills -a antigravity

# video-use (hapus jeda, filler words, bad takes)
npx skills add browser-use/video-use -a antigravity
```

## Quick Start

```bash
git clone https://github.com/amirisback/template-ai-video-generator.git
cd template-ai-video-generator
```

Setelah di-clone:
1. Salin aset mentah ke `raw-footage/` dan referensi gaya ke `references/`.
2. Pilih alur kerja yang diinginkan (AI video editing atau AI drama series).
3. Pastikan file kredensial (`.env`) tidak pernah di-commit ke repository.

## Catatan Keamanan & Lisensi Pihak Ketiga

- **Kredensial:** Simpan API key (misalnya ElevenLabs untuk `video-use`) di file `.env` lokal dan jangan membagikannya di screenshot atau commit.
- **Tinjau perintah:** Selalu periksa perintah dan sumber skill pihak ketiga sebelum dijalankan.
- **Lisensi Remotion:** Gratis untuk individu dan perusahaan hingga 3 karyawan; di atas itu memerlukan lisensi komersial.
- **`edge-tts`:** Merupakan client tidak resmi untuk layanan suara online Microsoft Edge.

Detail lebih lanjut tentang pelaporan keamanan tersedia di [`SECURITY.md`](SECURITY.md).

## Dokumen Komunitas

- [Code of Conduct](CODE_OF_CONDUCT.md) — Pedoman perilaku kontributor dan komunitas
- [Security Policy](SECURITY.md) — Panduan pelaporan kerentanan & praktik keamanan
- [License](LICENSE) — Apache License 2.0

## Lisensi

```text
Copyright 2027 Muhammad Faisal Amir

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
