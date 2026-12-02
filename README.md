# Refactoring UI Skill (Modular Edition for Antigravity)

Skill desain UI berbasis prinsip [Refactoring UI](https://www.refactoringui.com/) oleh Adam Wathan & Steve Schoger, dirancang ulang dengan arsitektur **progressive disclosure** agar hemat *context window*, presisi saat terpicu, dan mencegah tampilan generik khas AI.

## Keunggulan

- **Hemat Token (Progressive Disclosure):** File inti `SKILL.md` dijaga tetap ramping (< 3.5 KB). Agent hanya membaca file referensi spesifik saat benar-benar dibutuhkan.
- **Trigger Presisi:** Hanya aktif saat membuat halaman/komponen baru, merancang sistem desain, menulis *UI copy*, atau melakukan *UI/UX design review*—tidak mengganggu task CSS atau *bug fix* kecil.
- **Anti Generic AI UI:** Memuat daftar pola generik AI (gradien ungu, kartu seragam, *copy* kaku) beserta alternatif konkretnya.
- **Framework Agnostic:** Contoh kode Tailwind CSS di referensi diperlakukan sebagai konsep visual yang otomatis disesuaikan dengan *styling stack* proyek Anda (Vanilla CSS, CSS Modules, Tailwind, dll.).

## Struktur Direktori

```text
.
├── README.md
└── skills/
    └── refactoring-ui/
        ├── SKILL.md
        └── references/
            ├── design-thinking.md
            ├── color-typography.md
            ├── components-forms.md
            └── copywriting.md
```

| File | Fungsi |
|---|---|
| `skills/refactoring-ui/SKILL.md` | File inti: filosofi, *anti-AI defaults*, *audit checklist*, *common mistakes*, dan aturan routing ke `references/`. |
| `references/design-thinking.md` | Spektrum kepribadian desain, *domain anchors*, strategi layout berbasis konten, kepadatan informasi, dan pola navigasi. |
| `references/color-typography.md` | Teori & psikologi warna, saturasi HSL, hierarki visual, skala tipografi, sistem *spacing*, layout, dan *dark mode*. |
| `references/components-forms.md` | Variasi komponen berbasis konteks (card, nav, button, table), *mobile-first*, *shadows*, ikon, *empty state*, form, aksesibilitas, dan animasi. |
| `references/copywriting.md` | Panduan menulis *UI copy* yang natural seperti manusia, menghindari pola bahasa khas AI, dan *copy gut-check*. |

## Panduan Instalasi Cepat untuk Antigravity

### 1. Level Workspace / Project (Rekomendasi Utama)

Salin folder `skills/refactoring-ui` ke direktori `.agent/skills/` di root proyek Anda agar skill hanya aktif pada proyek tersebut dan dapat di-commit bersama tim:

```bash
mkdir -p /path/ke/proyek-anda/.agent/skills
cp -r skills/refactoring-ui /path/ke/proyek-anda/.agent/skills/
```

### 2. Level Global

Salin folder `skills/refactoring-ui` ke direktori skills global Antigravity agar tersedia di semua workspace:

```bash
mkdir -p ~/.gemini/antigravity/skills
cp -r skills/refactoring-ui ~/.gemini/antigravity/skills/
```

## Contoh Prompt di Antigravity

Gunakan prompt yang spesifik pada tujuan desain atau review:

- **Merancang halaman baru:**
  > "Gunakan skill `refactoring-ui` untuk merancang dashboard fintech berbasis data dengan gaya formal dan *reserved*."
- **Menentukan sistem warna & tipografi:**
  > "Buatkan palet warna HSL dengan saturasi *muted*, skala tipografi, dan tema *dark mode* untuk aplikasi dokumentasi developer."
- **Review UI/UX & komponen:**
  > "Lakukan *design audit* pada halaman checkout dan komponen form di `src/pages/Checkout.tsx` menggunakan checklist `refactoring-ui`."
- **Memperbaiki UI Copy:**
  > "Tulis ulang *headline*, subheading, dan teks tombol CTA di landing page ini supaya terdengar natural dan bebas gaya bahasa AI."

## Credits & Lisensi

Terinspirasi dari buku [Refactoring UI](https://www.refactoringui.com/) oleh Adam Wathan & Steve Schoger. Skill ini tidak menggantikan bukunya—sangat disarankan untuk membaca buku aslinya.

Lisensi: [MIT](LICENSE)
