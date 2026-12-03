# HANDOFF — Web-SiapASN.online

## Metadata

- **Project Name:** `Web-SiapASN.online`
- **Last Updated (UTC):** `2026-12-03T06:10:26Z`
- **Active Branch:** `main`
- **Latest Verified Commit SHA (sebelum commit handoff ini):** `ba1f85c` (`ba1f85ce4110cd8f8716f952c7bfcd6b673cabad` — `chore(handoff): update progress, context index, and backup`)
- **GitHub Remote:** https://github.com/tlr13/Web-SiapASN.online (visibilitas saat ini: `PUBLIC`)
- **Google Drive Root Context:** https://drive.google.com/drive/folders/1hjo9jwfVvJGoAoH5eMMHkUw2RfzqY2OI (`Antigravity-Context`)
- **Google Drive Project Folder:** https://drive.google.com/drive/folders/1IV17LvQ6dFgZNjhDFH-MYvHdnkL3wUCD (`Antigravity-Context/Web-SiapASN.online`)

---

## Ringkasan Project & Tujuan Saat Ini

Repository `Web-SiapASN.online` disiapkan untuk pengembangan aplikasi web **SiapASN.online**. Pada tahap inisialisasi ini, fokus utama adalah membangun fondasi **hybrid backup & account handoff** (GitHub untuk kode + dokumen konteks ringan, Google Drive untuk dokumen referensi PDF/Office berukuran besar) agar pekerjaan dapat dilanjutkan secara mulus lintas sesi, perangkat, maupun akun Antigravity tanpa bergantung pada riwayat chat sebelumnya.

---

## Status Terakhir & Fitur yang Sudah Selesai

- [x] Inspeksi repository Git (`main` tersinkronisasi dengan `origin/main` pada commit `ba1f85c`).
- [x] Pembuatan & migrasi struktur folder Google Drive pada akun Antigravity saat ini secara otomatis via `gdrive` CLI:
  - Root: `Antigravity-Context` (`1hjo9jwfVvJGoAoH5eMMHkUw2RfzqY2OI`)
  - Project: `Antigravity-Context/Web-SiapASN.online` (`1IV17LvQ6dFgZNjhDFH-MYvHdnkL3wUCD`)
- [x] Pembuatan kerangka handoff & manajemen konteks dalam repository:
  - `HANDOFF.md`
  - `docs/CONTEXT_INDEX.md`
  - `docs/context/README.md`
  - `docs/plans/README.md`
  - `.agent/rules/project-context.md`
  - `.gitignore` (perlindungan secret + pengecualian `context-local/`).
- [ ] Unggah PDF referensi ke Google Drive & ekstraksi ringkasan ke `docs/context/` — **belum dilakukan karena belum ada file PDF yang terdeteksi terlampir pada sesi ini**.

---

## Keputusan Arsitektur & Konteks Penting

1. **Strategi Penyimpanan Hybrid (GitHub + Google Drive):**
   - Semua kode sumber, rencana implementasi (`docs/plans/`), catatan handoff (`HANDOFF.md`), indeks referensi (`docs/CONTEXT_INDEX.md`), dan ringkasan spesifikasi ringan (`docs/context/`) disimpan di GitHub.
   - Dokumen biner/PDF referensi berukuran besar disimpan di Google Drive `Antigravity-Context/Web-SiapASN.online` dan tidak di-commit ke Git (salinan sementara lokal hanya di `context-local/`).
2. **Keamanan & Hygiene:**
   - `.gitignore` dikonfigurasi sejak awal untuk memblokir file `.env*` (kecuali template `.env.example`/`.env.sample`/`.env.template`), private keys (`*.pem`, `*.key`, `id_rsa*`, `id_ed25519*`), kredensial JSON, dan direktori `context-local/`.
   - **Catatan Visibilitas Repo:** Repository GitHub `tlr13/Web-SiapASN.online` saat ini berstatus **PUBLIC**. Bila dokumen ringkasan atau kode nanti memuat informasi internal/non-publik, pertimbangkan mengubah repository menjadi **Private** di GitHub terlebih dahulu.
3. **Sharing Google Drive:**
   - Folder `Antigravity-Context` dibuat dengan izin default privat (tidak dibagikan ke publik / tidak memakai `--type anyone`).

---

## Pekerjaan Sedang Berjalan (WIP) & Masalah Terbuka

1. **File PDF Belum Terdeteksi di Sesi Ini:**
   - Pada saat setup backup hybrid dijalankan, tidak ditemukan file PDF di `/home/antigravity/upload/` maupun di dalam repository lokal.
   - Folder Google Drive tujuan sudah siap menerima unggahan segera setelah user melampirkan file PDF-nya.
2. **Inisialisasi Codebase Web Belum Dimulai:**
   - Repository saat ini belum memiliki framework/kode aplikasi (baru berisi `README.md` dan struktur handoff/dokumentasi).

---

## Langkah Berikutnya (Next Steps)

1. **Lampirkan / unggah file PDF referensi project** pada sesi berikutnya, lalu jalankan unggah otomatis ke folder Google Drive `1IV17LvQ6dFgZNjhDFH-MYvHdnkL3wUCD`, perbarui tabel di [`docs/CONTEXT_INDEX.md`](docs/CONTEXT_INDEX.md), dan ekstrak ringkasan spesifikasi utamanya ke `docs/context/`.
2. **Tinjau visibilitas repository GitHub** (`PUBLIC` vs `PRIVATE`) sesuai kebutuhan kerahasiaan project sebelum menyimpan spesifikasi bisnis atau kode privat.
3. **Buat rencana arsitektur & implementasi awal** di `docs/plans/` berdasarkan spesifikasi dari PDF referensi (tech stack, struktur halaman, autentikasi, database, deployment).
4. **Scaffold codebase aplikasi web** `Web-SiapASN.online` dan perbarui bagian *Cara Menjalankan & Menguji* di dokumen ini dengan perintah build/dev/test aktual.
5. *(Opsional saat pindah akun Antigravity)* Jika ingin melanjutkan di akun Google lain, bagikan folder root `Antigravity-Context` (`1hjo9jwfVvJGoAoH5eMMHkUw2RfzqY2OI`) ke email akun baru secara eksplisit (`writer`).

---

## Cara Menjalankan & Menguji

Codebase aplikasi belum diinisialisasi sehingga belum ada perintah build/test aplikasi. Untuk memverifikasi kesehatan repository dan koneksi backup saat ini:

```bash
# Cek status Git dan riwayat commit terbaru
git status --short --branch
git log -n 5 --oneline

# Cek status autentikasi & isi folder konteks di Google Drive
gdrive auth status
gdrive readonly ls 1IV17LvQ6dFgZNjhDFH-MYvHdnkL3wUCD --max 100
```

---

## Referensi File Kunci

- [`README.md`](README.md) — Deskripsi singkat repository.
- [`HANDOFF.md`](HANDOFF.md) — Dokumen handoff utama (file ini).
- [`docs/CONTEXT_INDEX.md`](docs/CONTEXT_INDEX.md) — Indeks folder & dokumen referensi Google Drive.
- [`docs/context/`](docs/context/README.md) — Ringkasan teks ringan dari dokumen PDF/Office.
- [`docs/plans/`](docs/plans/README.md) — Rencana implementasi dan desain teknis.
- [`.agent/rules/project-context.md`](.agent/rules/project-context.md) — Aturan otomatis pembacaan konteks untuk sesi AI berikutnya.
- [`.gitignore`](.gitignore) — Aturan secret-guard dan pengecualian biner/lokal.
