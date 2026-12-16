# Monster Researcher RPG

Build web Godot v2.1.0 yang mandiri di repo ini, diterbitkan lewat GitHub Pages dari branch `main` folder root.

Main di sini: https://adriann22451-code.github.io/monster-researcher-pages/

Seluruh berkas build sudah ter-commit di root repo: `index.html`, `index.js`, `index.wasm`, `index.pck`, audio worklet, service worker, halaman offline, manifest, dan ikon. Situs tidak mengambil berkas dari layanan lain saat diterbitkan.

Workflow `.github/workflows/verify-build.yml` hanya memeriksa kelengkapan build yang ter-commit (daftar berkas wajib, ukuran `index.wasm`/`index.pck` terhadap `index.html`, serta header berkas) setiap ada push ke `main`. Workflow itu tidak mengunduh atau menyegarkan build dari luar repo.

Repo sumber tetap privat: `adriann22451-code/monster-researcher` (folder `godot/`). Untuk memperbarui game, commit build Godot web baru ke root repo ini; GitHub Pages akan menerbitkannya dari branch `main`.
