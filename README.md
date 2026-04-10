# ⚡ AppForge AI & CodeForge AI

> Dua tool web single-file HTML untuk generate struktur aplikasi dan schema database menggunakan AI — multi-provider, zero installation.

![Status](https://img.shields.io/badge/status-done-brightgreen)
![Type](https://img.shields.io/badge/type-Single%20File%20HTML-orange)
![Providers](https://img.shields.io/badge/providers-Groq%20%7C%20OpenRouter%20%7C%20Gemini%20%7C%20Anthropic-purple)
![Install](https://img.shields.io/badge/install-none%20required-blue)

---

## 🎯 Tentang Proyek

**AppForge AI** — deskripsikan aplikasi yang kamu inginkan dalam bahasa natural → AI generate struktur, fitur, dan boilerplate code.

**CodeForge AI** — deskripsikan kebutuhan data → AI generate schema database, query SQL, dan kode model.

Keduanya dibangun sebagai **single HTML file** — tidak perlu install apapun, tidak perlu server, buka langsung di browser.

---

## ✨ Fitur

### AppForge AI
- 📝 Input deskripsi aplikasi dalam Bahasa Indonesia / Inggris
- 🏗️ Output: struktur folder, fitur list, tech stack recommendation, boilerplate code
- 🎨 UI preview sederhana dari aplikasi yang akan dibuat
- 💾 Export hasil sebagai file teks / markdown

### CodeForge AI
- 🗄️ Input deskripsi kebutuhan data / bisnis
- 📊 Output: schema database (SQL CREATE TABLE), ERD tekstual, sample queries
- 🔄 Support: MySQL, PostgreSQL, SQLite
- 📋 Copy-paste ready output

### Fitur Bersama
- 🔀 **Multi-provider** — Groq, OpenRouter, Gemini API, Anthropic API
- 🔑 API key tersimpan di localStorage (tidak dikirim ke server apapun)
- 📱 Responsive — bisa dipakai di HP
- 🚫 **Zero install** — satu file HTML, double-click langsung jalan
- ⚡ Groq & OpenRouter ada free tier — bisa pakai tanpa bayar

---

## 🏗️ Arsitektur Single-File

```
appforge.html (± 800 baris)
├── <style>         CSS inline — tidak ada external dependency
├── <div>           UI: form input, settings panel, output area
└── <script>
    ├── CONFIG      Daftar provider & model yang tersedia
    ├── APIClient   Abstraksi panggilan ke berbagai provider
    ├── Prompts     System & user prompt templates
    ├── UIManager   Handle interaksi user
    └── Storage     localStorage untuk API key & history
```

---

## 🔑 Setup API Key

Tidak perlu mendaftar ke semua provider — cukup satu. Urutan rekomendasi:

| Provider | Free Tier | Kualitas | Link Daftar |
|----------|-----------|----------|-------------|
| **Groq** | ✅ Gratis, cepat | ⭐⭐⭐⭐ | https://console.groq.com |
| **OpenRouter** | ✅ Beberapa model gratis | ⭐⭐⭐⭐⭐ | https://openrouter.ai |
| **Gemini** | ✅ Gratis (limit) | ⭐⭐⭐⭐ | https://aistudio.google.com |
| **Anthropic** | ❌ Berbayar | ⭐⭐⭐⭐⭐ | https://console.anthropic.com |

### Cara Set API Key di App
1. Buka file HTML di browser
2. Klik ikon ⚙️ (Settings)
3. Pilih Provider
4. Paste API key
5. Klik Save — key tersimpan di browser, tidak kemana-mana

---

## 💡 Contoh Penggunaan

### AppForge AI

**Input:**
```
Buat aplikasi manajemen inventori untuk toko kelontong kecil.
Fitur: tambah/edit/hapus produk, tracking stok, notifikasi stok rendah, laporan harian.
Target user: pemilik toko yang tidak terlalu tech-savvy.
Tech: harus bisa jalan offline.
```

**Output yang dihasilkan:**
```
📁 Struktur Folder
├── index.html
├── css/style.css
├── js/
│   ├── app.js
│   ├── db.js        (IndexedDB untuk offline storage)
│   ├── products.js
│   └── reports.js
└── manifest.json    (PWA untuk install di HP)

🔧 Tech Stack
- Pure HTML/CSS/JS (no framework — mudah dipelajari)
- IndexedDB untuk storage offline
- Chart.js untuk grafik laporan
- PWA untuk installable di Android/iOS

✨ Fitur Detail
[... daftar fitur lengkap ...]

💻 Boilerplate Code
[... kode starter ...]
```

### CodeForge AI

**Input:**
```
Sistem manajemen karyawan: data personal, jabatan, departemen, riwayat gaji, dan absensi bulanan.
```

**Output:**
```sql
-- Schema Database: HR Management System
CREATE TABLE departments (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(100) NOT NULL,
    manager_id  INT,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE employees (
    id            INT PRIMARY KEY AUTO_INCREMENT,
    nik           VARCHAR(20) UNIQUE NOT NULL,
    full_name     VARCHAR(100) NOT NULL,
    department_id INT,
    position      VARCHAR(100),
    join_date     DATE,
    status        ENUM('active','inactive') DEFAULT 'active',
    FOREIGN KEY (department_id) REFERENCES departments(id)
);
-- [... tabel lengkap ...]
```

---

## 🔧 Troubleshooting

| Masalah | Solusi |
|---------|--------|
| API key tidak tersimpan | Cek browser tidak dalam Incognito mode |
| Error "CORS blocked" | Gunakan provider lain; beberapa butuh HTTPS |
| Output terpotong | Kurangi kompleksitas input; atau naikan max_tokens di settings |
| Groq rate limit | Tunggu 1 menit, atau ganti ke model yang lebih kecil |

---

## 📁 Struktur Repo

```
03-appforge-codeforge-ai/
├── README.md
├── appforge.html          # Tool AppForge AI (single file)
├── codeforge.html         # Tool CodeForge AI (single file)
├── docs/
│   ├── provider-setup.md  # Panduan setup tiap API provider
│   └── prompt-design.md   # Desain prompt yang digunakan
└── screenshots/
    └── (screenshot demo)
```

> 💡 **Catatan:** File HTML utama (`appforge.html`, `codeforge.html`) berisi source code lengkap. Buka langsung di browser untuk langsung pakai.

---

## 🔗 Referensi Provider

- [Groq Console](https://console.groq.com) — paling cepat, free tier generous
- [OpenRouter](https://openrouter.ai) — akses 100+ model dari satu API
- [Google AI Studio](https://aistudio.google.com) — Gemini gratis
- [Anthropic Console](https://console.anthropic.com) — Claude API

---

*Part of [Budhi's AI Engineer Portfolio](https://github.com/budhi/ai-portfolio)*
