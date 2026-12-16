# Contributing Guide

Panduan standar kolaborasi Git untuk tim pengembangan proyek **Git Standards Practice** (Mata Kuliah Standarisasi Coding — Minggu 10). Dokumen ini wajib diikuti oleh seluruh kontributor agar riwayat kode tetap bersih, terstruktur, dan siap untuk proses CI/CD.

## 🛠️ Tech Stack Proyek

- **Runtime & Package Manager:** Node.js (v22.x) & npm (v10.x)
- **Bahasa Pemrograman:** JavaScript (ES6+) / HTML5
- **Version Control & Hosting:** Git & GitHub
- **Commit & Quality Automation:** Husky, `@commitlint/cli`, `@commitlint/config-conventional`, `lint-staged`, ESLint, Prettier

---

## 📌 Branch Convention

Format penamaan branch wajib mengikuti pola:

```text
<type>/<short-description>
```

| Type | Kegunaan | Contoh |
|------|----------|--------|
| `feature/` | Penambahan fitur baru | `feature/123-user-login` |
| `fix/` | Perbaikan bug non-darurat | `fix/cart-total` |
| `hotfix/` | Perbaikan darurat di production | `hotfix/payment-down` |
| `refactor/` | Refactoring tanpa ubah perilaku | `refactor/order-service` |
| `docs/` | Pembaruan dokumentasi | `docs/api-reference` |
| `test/` | Penambahan atau perbaikan test | `test/checkout-flow` |
| `chore/` | Maintenance, config, dependencies | `chore/update-deps` |

**Aturan:**
- Gunakan huruf kecil (*lowercase*) semua
- Gunakan tanda hubung (*hyphen* `-`), dilarang memakai spasi atau underscore (`_`)
- Sertakan nomor tiket/issue bila tersedia (contoh: `feature/201-product-search`)
- Panjang nama branch maksimal 50 karakter
- Selalu buat branch baru dari `main` terbaru

**Contoh Penamaan Branch:**
- ✅ **Benar:** `feature/101-hello-world`, `fix/product-detail-price`, `docs/contributing-guide`
- ❌ **Salah:** `Feature_Login`, `tambah fitur baru`, `fixBug`, `update-1`

---

## 📝 Commit Convention

Proyek ini menerapkan standar **Conventional Commits** dengan format:

```text
<type>(<scope>): <subject>
```

**Type yang Diizinkan:**
`feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`

**Aturan:**
- Gunakan *lowercase* untuk `type`, `scope`, dan awal `subject`
- Tulis `subject` dalam *imperative mood* (kata kerja perintah, misalnya `add`, `fix`, `update`, bukan `added`/`menambahkan`)
- Jangan akhiri `subject` dengan tanda titik (`.`)
- Panjang baris *header* maksimal 72 karakter (disarankan `subject` ≤ 50 karakter)
- Jika ada body commit, pisahkan dengan 1 baris kosong
- Cantumkan referensi issue di footer bila relevan, misalnya: `Closes #123`

**Contoh Commit Message:**
- ✅ **Benar:**
  - `feat(auth): add JWT refresh token`
  - `fix(cart): correct total when discount applied`
  - `docs(readme): update installation steps`
  - `refactor(order): simplify checkout validation`
- ❌ **Salah:**
  - `wip` *(tidak ada type, tidak deskriptif)*
  - `Update README.` *(huruf kapital & diakhiri titik)*
  - `fix bug login` *(tidak memakai format `<type>(<scope>): <subject>`)*
  - `feat(user): Added upload avatar feature` *(bukan imperative mood & kapital)*

---

## 🔀 Pull Request (PR)

Setiap perubahan yang akan digabungkan ke branch `main` wajib melalui **Pull Request** dengan ketentuan:
- **Judul PR:** mengikuti format commit message (`<type>(<scope>): <subject>`)
- **Ukuran PR:** disarankan < 400 baris perubahan agar mudah di-review
- **Approval:** wajib mendapatkan minimal 1 persetujuan (*approval*) dari reviewer
- **CI Check:** wajib lolos seluruh pemeriksaan otomatis (lint, test, commitlint)
- **Strategi Merge:** gunakan **Squash and merge** agar riwayat `main` tetap bersih dan linear
- **Cleanup:** hapus branch fitur setelah PR berhasil di-merge

---

## 👀 Code Review

Gunakan label komentar berikut saat memberikan review agar komunikasi tim jelas dan konstruktif:
- `blocking:` — masalah kritis/bug/standar yang **harus diperbaiki** sebelum PR dapat di-merge
- `nit:` — saran perbaikan minor/gaya penulisan (bersifat opsional)
- `question:` — pertanyaan atau permintaan klarifikasi atas logika implementasi
- `praise:` — apresiasi atas kode atau solusi yang baik

---

## ⚙️ Workflow Harian

1. `git checkout main && git pull origin main` — pastikan berada di `main` paling mutakhir
2. `git checkout -b <type>/<short-description>` — buat branch baru sesuai konvensi
3. Kerjakan tugas dan buat commit secara atomik mengikuti *Conventional Commits*
4. `git push -u origin <type>/<short-description>` — unggah branch ke GitHub
5. Buka Pull Request di GitHub menggunakan template PR (Deskripsi, Perubahan, Tipe, Checklist, Referensi Issue)
6. Tunggu proses *code review* dan pemeriksaan CI hingga lolos
7. Lakukan **Squash and merge** setelah mendapatkan *approval*
8. Hapus branch remote dan lokal (`git branch -d <branch-name>`) serta sinkronkan `main`

---

## 🚫 Yang Dilarang

- **Push langsung ke `main`** tanpa melalui Pull Request dan review
- Menulis commit message tidak jelas seperti `wip`, `test`, `asdf`, `fix`, atau `update`
- Meng-commit berkas sensitif atau artefak lokal (`.env`, `node_modules/`, kredensial/token API)
- Melakukan `git push --force` atau `rebase` pada branch publik yang sudah di-push dan dipakai anggota tim lain
