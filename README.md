# Manoj Kumar — Editorial Portfolio (Phase 3)

A responsive cream-and-black personal portfolio, with bento projects, individual case studies, and subtle motion.

## Preview
Open `index.html` directly or run `python -m http.server 8080` from this folder.

## Personalize — one file
Open `portfolio-config.js` and fill in your email, GitHub, LinkedIn, resume file path, portrait image path, and project screenshot paths. GitHub and LinkedIn are configured. Blank links are automatically hidden; portrait, resume and authentic screenshots can be added later.

1. Put your photo at `assets/portrait.jpg` and set `portrait: "assets/portrait.jpg"`.
2. Put your resume at `assets/Manoj_Kumar_Resume.pdf` and set `resume: "assets/Manoj_Kumar_Resume.pdf"`.
3. Add authentic screenshots in `assets/` and update screenshot paths in the config.
4. Review the public social links and optionally add a professional email.
5. Review project case-study details for accuracy before publishing.

The project case studies are at `projects/stockwise-ai/index.html` and `projects/neural-network-creator/index.html`.

## Accessibility and interactions
Includes responsive layouts, reduced-motion support, keyboard focus styling, a skip link, dismissible menu with Escape, and image fallback behavior.

## Deploy
Upload the complete folder to GitHub Pages, Netlify, or Vercel. No build step is required.
