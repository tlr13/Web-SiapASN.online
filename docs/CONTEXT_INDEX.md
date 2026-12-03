# Context Index — Web-SiapASN.online

Dokumen ini menjadi indeks terpusat seluruh file referensi eksternal (PDF, dokumen Office, aset besar) untuk project **Web-SiapASN.online** yang disimpan di Google Drive agar repository Git tetap ringan, aman, dan mudah dipindahkan antar akun Antigravity.

## Lokasi Folder Google Drive

| Level | Nama Folder | Google Drive Folder ID | URL |
| :--- | :--- | :--- | :--- |
| Root Context | `Antigravity-Context` | `1exOz3rSHOuDFMqiBgiRG6gzqXEmakZID` | https://drive.google.com/drive/folders/1exOz3rSHOuDFMqiBgiRG6gzqXEmakZID |
| Project Folder | `Antigravity-Context/Web-SiapASN.online` | `1Aen6W3XWvD8MJ27JIxjbRZmqdejd_YAL` | https://drive.google.com/drive/folders/1Aen6W3XWvD8MJ27JIxjbRZmqdejd_YAL |

## Daftar File Referensi (PDF / Office)

| No | Nama File | Tipe | Google Drive ID | Google Drive URL | Ringkasan Lokal (`docs/context/`) | Peran / Ringkasan Konteks |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| — | *(Belum ada file yang diunggah)* | — | — | — | — | Menunggu file PDF dilampirkan oleh pemilik project untuk diunggah ke folder Drive dan diringkas ke `docs/context/`. |

## Aturan Pengelolaan File Referensi

1. **Jangan commit PDF/biner besar ke Git.** Simpan file PDF/Office sumber di folder Google Drive [`Antigravity-Context/Web-SiapASN.online`](https://drive.google.com/drive/folders/1Aen6W3XWvD8MJ27JIxjbRZmqdejd_YAL).
2. **Salinan kerja lokal sementara** (jika perlu diunduh untuk inspeksi/ekstraksi) hanya boleh diletakkan di direktori `context-local/` yang sudah diabaikan oleh `.gitignore`.
3. **Setiap kali PDF baru diunggah:**
   - Cek isi folder Drive terlebih dahulu agar tidak terjadi duplikasi:
     ```bash
     gdrive readonly ls 1Aen6W3XWvD8MJ27JIxjbRZmqdejd_YAL --max 100
     ```
   - Unggah file baru ke folder project:
     ```bash
     gdrive mutate upload "<local-file-path>" --parent 1Aen6W3XWvD8MJ27JIxjbRZmqdejd_YAL
     ```
   - Ambil URL file dengan `gdrive readonly url <FILE_ID>` lalu tambahkan baris baru ke tabel di atas.
   - Ekstrak ringkasan aturan, skema, atau spesifikasi penting ke file Markdown/JSON ringkas di `docs/context/` agar sesi AI berikutnya dapat langsung membacanya dari Git tanpa perlu mengunduh ulang PDF besar.
4. **Berbagi saat pindah akun Antigravity (hanya atas permintaan eksplisit):**
   - Jangan gunakan `--type anyone`. Bagikan folder root hanya ke email akun tujuan bila diminta:
     ```bash
     gdrive mutate share 1exOz3rSHOuDFMqiBgiRG6gzqXEmakZID --email <new-email> --role writer
     ```
