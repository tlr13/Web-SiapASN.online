# Project Context & Handoff Rules — Web-SiapASN.online

Setiap sesi AI/Antigravity baru yang membuka repository ini **wajib** mengikuti alur konteks berikut sebelum mulai menulis kode atau membuat keputusan arsitektur:

1. **Baca dokumen handoff utama terlebih dahulu:**
   - [`HANDOFF.md`](../../HANDOFF.md) — status terbaru, keputusan arsitektur, pekerjaan berjalan (WIP), langkah berikutnya, dan cara menjalankan/menguji project.
   - [`docs/CONTEXT_INDEX.md`](../../docs/CONTEXT_INDEX.md) — lokasi folder Google Drive (`Antigravity-Context/Web-SiapASN.online`) dan daftar file referensi PDF/Office.
   - [`docs/context/`](../../docs/context/) — ringkasan teks ringan dari spesifikasi/dokumen PDF agar tidak perlu mengunduh ulang biner besar.
   - [`docs/plans/`](../../docs/plans/) — rencana implementasi aktif dan arsip keputusan teknis.

2. **Kelola file referensi secara hybrid (GitHub + Google Drive):**
   - Jangan pernah commit file PDF/Office berukuran besar atau biner referensi ke Git.
   - Unggah PDF referensi ke folder Google Drive `Antigravity-Context/Web-SiapASN.online` (ID: `1IV17LvQ6dFgZNjhDFH-MYvHdnkL3wUCD`), catat URL/ID-nya di `docs/CONTEXT_INDEX.md`, dan simpan ringkasan pentingnya di `docs/context/`.
   - Jika perlu menyimpan salinan kerja lokal sementara, taruh hanya di `context-local/` (sudah masuk `.gitignore`).

3. **Jaga kebersihan secret & keamanan repository:**
   - Jangan pernah commit `.env`, `.env.*` (kecuali template `.env.example`/`.env.sample`/`.env.template`), private key (`*.pem`, `*.key`, `id_rsa*`, `id_ed25519*`), kredensial JSON (`*credentials*.json`, `*service-account*.json`), atau token/API key yang di-hardcode.
   - Perhatikan bahwa repository ini saat ini berstatus **PUBLIC** di GitHub; jangan simpan data internal sensitif sebelum visibilitas disesuaikan jika diperlukan.

4. **Perbarui handoff sebelum mengakhiri milestone:**
   - Selalu mutakhirkan `HANDOFF.md` (termasuk timestamp UTC, branch aktif, commit SHA, WIP, dan Next Steps) serta `docs/CONTEXT_INDEX.md` bila ada dokumen referensi baru sebelum melakukan push.
