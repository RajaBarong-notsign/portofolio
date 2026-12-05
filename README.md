# portofolio
# WYN ELIZZA — Retro-Modern Cream / Neo-Brutalist Portfolio 2026

Website portofolio single-page bergaya **Retro-Modern Cream / Neo-Brutalist Sticker** yang dibangun dengan **Vite + React 18 + TypeScript + Tailwind CSS + GSAP ScrollTrigger + Lenis + Three.js (`@react-three/fiber`)**.

## Menjalankan Proyek

```bash
npm install
npm run dev      # Server pengembangan Vite
npm run lint     # Pemeriksaan oxlint
npm run build    # Type-check TypeScript + build produksi (dist/)
npm run preview  # Pratinjau build produksi
```

## Kustomisasi Cepat (Tanpa Mengubah Komponen)

1. **Ubah semua teks, bio, skill, pendidikan, pengalaman, bahasa, proyek, dan sosial media**:
   Edit file `src/data/content.ts`.
2. **Ganti foto profil**:
   Timpa `public/images/profile.jpg` (otomatis memakai `object-fit: cover`). Jika file tidak ada, siluet SVG retro buatan sendiri akan tampil otomatis.
3. **Ganti gambar 5 proyek**:
   Timpa `public/images/project-1.jpg` hingga `public/images/project-5.jpg`. Jika file tidak ada, tekstur patung abstrak holografik prosedural akan dibuat otomatis via Canvas/SVG.

## Mode Pengujian URL Opsional
- `?fallback=css` — Memaksa mode CSS 3D Coverflow fallback (`perspective` + `rotateY`).
- `?reduced-motion=1` — Menguji tampilan `prefers-reduced-motion` secara langsung.
