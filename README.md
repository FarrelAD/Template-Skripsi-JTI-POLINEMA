# Template Skripsi JTI POLINEMA (LaTeX)

![Build Status](https://github.com/FarrelAD/Template-Skripsi-JTI-POLINEMA/actions/workflows/compile-latex.yml/badge.svg)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Template LaTeX terbuka untuk penyusunan **Proposal Skripsi** (Bab I–III) dan **Skripsi** (Bab I–VII) mengikuti format Jurusan Teknologi Informasi, Politeknik Negeri Malang (JTI POLINEMA).

> **Catatan Penting (Disclaimer):** Repository ini **bukan template resmi** dari Jurusan Teknologi Informasi maupun Politeknik Negeri Malang. Template ini dibuat dan dikelola secara independen oleh mahasiswa untuk memudahkan penulisan dokumen dengan LaTeX. Selalu periksa dan sesuaikan kembali format, tata letak lembar pengesahan, serta aturan penulisan dengan buku panduan skripsi terbaru dari program studi/jurusan Anda.

## Fitur Utama

- **Dual Build (Proposal & Skripsi)**: Satu struktur folder untuk menghasilkan `proposal.pdf` (Bab I–III) dan `skripsi.pdf` (Bab I–VII) sekaligus dari sumber bab yang sama.
- **Metadata Terpusat**: Cukup ubah identitas (judul, nama, NIM, dosen pembimbing, penguji, tahun) satu kali di `contents/metadata.tex`.
- **Format Standar JTI POLINEMA**: Kertas A4, Times 12pt (`mathptmx`), margin 4-3-3-3 cm, spasi 1,5, penomoran bab Romawi (`BAB I`, `BAB II`, ...), penomoran tabel dan gambar per bab, serta halaman tengah bawah.
- **Manajemen Sitasi Modern**: Menggunakan `biblatex` gaya APA dengan backend `biber` (`\parencite{...}` dan `\textcite{...}`).
- **Automated Build**: Dilengkapi workflow GitHub Actions untuk kompilasi PDF otomatis setiap `push` atau `pull_request`.

## Struktur Folder

```text
Template-Skripsi-JTI-POLINEMA/
├── .github/workflows/compile-latex.yml  # CI build proposal.pdf & skripsi.pdf
├── .latexmkrc                           # Konfigurasi default latexmk + biber
├── assets/
│   └── logo-polinema.png                # Logo Politeknik Negeri Malang
├── contents/
│   ├── metadata.tex                     # Identitas terpusat (edit di sini)
│   ├── preamble.tex                     # Paket & pengaturan format dokumen
│   ├── frontmatter/                     # Cover, pengesahan, abstrak, kata pengantar
│   └── chapters/                        # Bab I - VII
├── lampiran/                            # File lampiran tambahan
├── proposal.tex                         # Entry point Proposal Skripsi (Bab I - III)
├── skripsi.tex                          # Entry point Skripsi (Bab I - VII)
└── references.bib                       # Database referensi (BibLaTeX)
```

## Cara Menggunakan

### 1. Edit via VS Code (Direkomendasikan)
1. Pasang ekstensi **LaTeX Workshop**.
2. Buka folder repository ini di VS Code.
3. Ubah identitas di `contents/metadata.tex`, lalu tulis konten di `contents/frontmatter/` dan `contents/chapters/`.
4. Jalankan build (`Ctrl+Alt+B`). LaTeX Workshop akan menggunakan `.latexmkrc` secara otomatis.

### 2. Build via Command Line
Pastikan TeX Live atau MiKTeX sudah terpasang (termasuk `latexmk` dan `biber`):

```bash
# Build keduanya (proposal.pdf dan skripsi.pdf)
latexmk

# Build Proposal Skripsi saja
latexmk proposal.tex

# Build Skripsi saja
latexmk skripsi.tex

# Bersihkan file bantu hasil kompilasi
latexmk -C
```

### 3. Menggunakan Overleaf
1. Unduh repository ini sebagai file **ZIP**, lalu unggah ke Overleaf sebagai proyek baru.
2. Pada menu **Settings**, atur **Compiler** ke `pdfLaTeX` dan **TeX Live version** ke versi terbaru.
3. Pilih **Main document** (`proposal.tex` atau `skripsi.tex`) sesuai dokumen yang ingin dikompilasi.

### 4. Build Otomatis via GitHub Actions
Setiap kali Anda melakukan `push` ke branch `main` atau `master`, GitHub Actions akan mengompilasi `proposal.pdf` dan `skripsi.pdf`. Anda dapat mengunduh hasilnya di tab **Actions** → **Artifacts**.

## Daftar Periksa Kustomisasi

1. Edit seluruh macro di `contents/metadata.tex`.
2. Ganti isi `contents/frontmatter/abstrak-id.tex`, `abstrak-en.tex`, dan `kata-pengantar.tex`.
3. Periksa tata letak tanda tangan pada `pengesahan-proposal.tex` dan `pengesahan-skripsi.tex` sesuai panduan angkatan terbaru.
4. Ganti placeholder di `contents/chapters/` dengan isi penelitian Anda.
5. Ganti entri contoh di `references.bib` dengan referensi penelitian Anda.

## Tools Pendukung Riset (Opsional)

Selain template LaTeX ini, Anda dapat memanfaatkan dua *open-source CLI tool* terpisah berikut untuk membantu pengelolaan referensi dan riset *skripsi*. Keduanya **tidak wajib** digunakan—template tetap berjalan normal tanpa kedua *tool* ini.

### 1. [`refman`](https://github.com/FarrelAD/refman) — Manajemen PDF Referensi Berbasis Lockfile
Menjaga repository Git tetap ringan tanpa perlu menyimpan file PDF mentah di Git, sekaligus menjaga pustaka PDF lokal tetap *reproducible* antar perangkat menggunakan `references.lock.json`. Mendukung resolusi legal *Open Access* (Unpaywall, OpenAlex, Europe PMC, dan metadata OJS) serta *private mirror* opsional (folder cloud tersinkronisasi atau `rclone`).

- **Instalasi cepat** (standalone binary, tanpa Python):
  - Windows (PowerShell): `irm https://github.com/FarrelAD/refman/releases/latest/download/install.ps1 | iex`
  - macOS / Linux: `curl -LsSf https://github.com/FarrelAD/refman/releases/latest/download/install.sh | sh`
- **Mulai pakai** (mendeteksi `references.bib` otomatis):
  ```bash
  refman init
  refman lock --resolve
  refman status
  ```

### 2. [`refgraph`](https://github.com/FarrelAD/refgraph) — Visualisasi *Benang Merah* & Diagnostik Referensi
Mengubah `references.bib` (serta opsional catatan bacaan / matriks sintesis) menjadi dashboard HTML interaktif *offline* untuk menelusuri *benang merah* penelitian (*Papers → Challenges/Themes → Gaps → RQs → ROs*), jaringan kemiripan paper, dan deteksi *orphan references* maupun *citekey* yang belum terselesaikan. Otomatis mewarisi konfigurasi `refman.toml` jika tersedia.

- **Instalasi cepat** (standalone binary, tanpa Python):
  - Windows (PowerShell): `irm https://github.com/FarrelAD/refgraph/releases/latest/download/install.ps1 | iex`
  - macOS / Linux: `curl -LsSf https://github.com/FarrelAD/refgraph/releases/latest/download/install.sh | sh`
- **Mulai pakai**:
  ```bash
  refgraph init
  refgraph check
  refgraph serve
  ```

## Catatan

Template ini menggunakan `pdflatex` dengan backend `biber` untuk sitasi (bukan `bibtex`). Pastikan editor atau IDE Anda dikonfigurasi menggunakan `biber`.

## Lisensi

Template ini dirilis di bawah lisensi [MIT](LICENSE). Silakan gunakan, modifikasi, dan bagikan kembali secara bebas.
