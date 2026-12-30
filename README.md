# Tirumalasetty Pranavi Sai — Personal Portfolio

A clean, responsive personal portfolio built with **React**, **TypeScript**, **Vite**, and modular CSS.

## Local Setup & Commands

```bash
npm install
npm run dev       # Start local development server
npm run build     # Type-check and build production bundle to dist/
npm run preview   # Preview the production build locally
```

## Centralized Data Files

All portfolio content lives in `src/data/` so you can update details without touching UI components:

- `src/data/personal.ts` — Name, bio, location, email, phone, GitHub, LinkedIn, profile photo, and resume URL.
- `src/data/education.ts` — Academic timeline entries.
- `src/data/skills.ts` — Editable skill categories (currently only verified skills from your certificates and public `AgriCare-AI` repository).
- `src/data/projects.ts` — Projects, descriptions, key features, technologies, screenshots, GitHub links, and live demo URLs.
- `src/data/certifications.ts` — Certificate metadata, image filenames, and download flags.

## Adding Remaining Assets

Your uploaded profile photograph is already placed untouched at:

- `public/assets/pranavi-profile.jpg`

To activate certificate previews, original-file downloads, and resume download:

1. Copy your original certificate images into `public/assets/`:
   - `public/assets/certi.webp`
   - `public/assets/cer.webp`
2. Open `src/data/certifications.ts` and set `imageAvailable: true` for each entry.
3. Optionally place your resume PDF at `public/assets/resume.pdf` and set `resumeUrl: '/assets/resume.pdf'` in `src/data/personal.ts`.
4. To add project screenshots, place them in `public/assets/` and set `screenshotUrl` in `src/data/projects.ts`.

## Deployment

### Vercel / Netlify / Render Static Site

- **Build command:** `npm run build`
- **Output directory:** `dist`
- No environment variables or backend server are required.
