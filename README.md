# Personal Dimension — Portfolio

[![HTML](https://img.shields.io/badge/HTML5-static-orange)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-custom-blue)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow)](https://developer.mozilla.org/docs/Web/JavaScript)

> An interactive personal portfolio built around editorial layouts, motion, and dimensional UI elements.

**Language / Bahasa:** English | [Bahasa Indonesia](#bahasa-indonesia)

## Overview

Personal Dimension is a single-page portfolio that presents a personal profile, selected work, capabilities, creative approach, and contact information. Its visual direction combines an editorial layout with a restrained 3D card aesthetic.

The repository is intentionally lightweight: the site is delivered as static HTML, CSS, and JavaScript rather than a framework-based application.

## Highlights

- Editorial hero and About sections.
- Fixed 3D playing-card-style hero element animated in response to scrolling.
- Draggable identity badge with an SVG lanyard.
- Selected-work carousel with pointer/touch interaction, navigation controls, and project detail dialogs.
- Capability and creative-approach sections.
- Contact link using email.
- Responsive layouts and a reduced-motion media query.

## Technology

| Technology | Purpose |
| --- | --- |
| HTML5 | Page structure |
| CSS | Layout, responsive styling, card depth, and visual effects |
| Vanilla JavaScript | Interactions and UI state |
| GSAP 3 | Animation |
| GSAP ScrollTrigger | Scroll-linked animation |
| GSAP Draggable / InertiaPlugin | Drag interaction support |
| Lenis | Smooth scrolling |
| Google Fonts | Manrope and DM Mono |

GSAP plugins and Lenis are loaded from jsDelivr CDN. Fonts are loaded from Google Fonts. A network connection is therefore required for those external resources.

## Run locally

No build step or package installation is required.

1. Clone the repository.
2. Open the project directory.
3. Serve the directory with any static web server, or open `index.html` in a browser.

Example using Python:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Project files

```text
.
├── index.html          # Main static website and deployment entry point
└── index (3).html      # Duplicate snapshot currently matching index.html
```

Keep `index.html` at the repository root for static hosting platforms that use the root entry point by default.

## Customization

- **Profile and section copy:** edit the corresponding text in `index.html`.
- **Contact email:** find the `mailto:` link in the contact section and replace it with the intended address.
- **Colors and typography:** edit the CSS custom properties in the `:root` block and the font imports in the document head.
- **Project cards:** update the project card markup and the `projectInfo` data in the JavaScript section together so the carousel and detail dialog stay consistent.
- **Motion:** adjust the GSAP timelines and ScrollTrigger configuration in the script. Preserve the reduced-motion behavior when changing animations.

## Deployment

This is a static website. Deploy the repository root to a static hosting provider such as GitHub Pages, Netlify, Cloudflare Pages, or Vercel.

No server-side runtime or database is defined in this repository.

## Accessibility and performance notes

- The stylesheet includes a `prefers-reduced-motion` media query.
- Test pointer, touch, and keyboard interactions after changing the carousel or draggable badge.
- External CDN resources can fail when offline or blocked.
- Test the layout at narrow mobile widths as well as desktop widths.

## Current scope

This README describes the implementation in the repository. It does not imply that features shown in project descriptions are independently deployed products or that every planned portfolio item is complete.

---

# Bahasa Indonesia

## Ringkasan

Personal Dimension adalah website portofolio personal satu halaman untuk menampilkan profil, karya pilihan, kemampuan, pendekatan kreatif, dan informasi kontak. Arah visualnya menggabungkan tata letak editorial dengan elemen antarmuka bergaya kartu 3D.

Proyek ini menggunakan HTML, CSS, dan JavaScript biasa. Tidak ada framework aplikasi maupun backend yang didefinisikan di repository ini.

## Fitur

- Bagian Hero dan About dengan tata letak editorial.
- Elemen kartu 3D yang bergerak mengikuti scroll.
- Kartu identitas yang dapat ditarik dengan tali berbasis SVG.
- Carousel karya dengan interaksi mouse dan layar sentuh.
- Kontrol navigasi dan dialog detail proyek.
- Bagian kemampuan dan pendekatan kreatif.
- Tautan kontak melalui email.
- Tampilan responsif dan dukungan preferensi reduced motion.

## Teknologi

| Teknologi | Kegunaan |
| --- | --- |
| HTML5 | Struktur halaman |
| CSS | Layout, responsivitas, kedalaman kartu, dan efek visual |
| Vanilla JavaScript | Interaksi dan logika antarmuka |
| GSAP 3 + ScrollTrigger | Animasi dan animasi berbasis scroll |
| Draggable / InertiaPlugin | Dukungan interaksi drag |
| Lenis | Smooth scrolling |
| Google Fonts | Font Manrope dan DM Mono |

GSAP, plugin terkait, dan Lenis dimuat melalui CDN jsDelivr. Font dimuat melalui Google Fonts, sehingga koneksi internet dibutuhkan agar seluruh resource eksternal dapat dimuat.

## Menjalankan secara lokal

Tidak membutuhkan instalasi package atau proses build.

1. Clone repository.
2. Masuk ke folder proyek.
3. Jalankan menggunakan static web server atau buka `index.html` di browser.

Contoh dengan Python:

```bash
python -m http.server 8000
```

Buka `http://localhost:8000`.

## Struktur file

```text
.
├── index.html          # Website utama dan entry point hosting
└── index (3).html      # Salinan yang saat ini identik dengan index.html
```

## Kustomisasi

- **Profil dan teks:** ubah teks terkait di `index.html`.
- **Email:** ganti alamat pada tautan `mailto:`.
- **Warna dan font:** ubah CSS custom properties di blok `:root` dan impor font.
- **Kartu proyek:** sesuaikan markup kartu dan objek `projectInfo` agar carousel serta dialog detail tetap sinkron.
- **Animasi:** ubah timeline GSAP dan konfigurasi ScrollTrigger dengan tetap mempertahankan dukungan reduced motion.

## Deployment

Website ini bersifat statis dan dapat di-deploy melalui GitHub Pages, Netlify, Cloudflare Pages, atau Vercel. Gunakan root repository sebagai direktori publikasi. Tidak ada backend atau database yang didefinisikan.

## Catatan

Dokumentasi ini mengikuti kode yang tersedia di repository. Deskripsi proyek di dalam portofolio tidak otomatis berarti seluruh proyek tersebut sudah selesai atau aktif digunakan.
