# Karim Alashry: The Story Behind the Character (Issue #01)

An interactive comic-book portfolio. Static HTML, CSS and vanilla JavaScript (CSS 3D transforms, IntersectionObserver, requestAnimationFrame). No backend, no build step, no JS libraries. Google Fonts (Syne, DM Sans, Bangers, Cairo) load online and fall back to system fonts offline.

## How it reads
11 "pages": cover, Journey, Skills, Missions, Save the Customer (playable cases), Education, Certifications, Creative Universe, Photography, Creative Universe gallery, and Contact (which closes with "TO BE CONTINUED..."). Desktop shows a `PAGE n / 11` indicator; phones and tablets get a bottom bar with the same progress, and the card grids become swipeable carousels. Reduced-motion users get the same content with no 3D or scroll animation; tablets and phones get lighter motion.

## Folder structure
```
karim-portfolio/
  index.html
  README.md
  Karim_Alashry_CV.pdf
  assets/
    images/
      karim-character-panels.png      official multi-panel image (source)
      karim-comic-portrait.png/.webp  central portrait (png = full-res source, webp = used on page)
      crop-voice / photo / cx / team / creative / rap / face .webp   panel crops
      photo-01 ... photo-05.webp      photographs, in the order you supplied them
    audio/karim-universe-soundtrack.mp3
  previews/
    open-cage-preview.mp4/.jpg   لعنة القفص المفتوح
    replay-curse-preview.mp4/.jpg   لعنة الإعادة
    version-tani-preview.mp4/.jpg   VERSION تاني
```

## Run locally
```
python3 -m http.server 8000
```
then open http://localhost:8000

## Editing
- **Text/data**: experience, skills, missions, videos, photos and certificates are arrays at the top of the `<script>` in `index.html` (`XP`, `CATS`, `MIS`, `VIDEOS`, `PHOTOS`, `CERTS`).
- **Interactive parts**: `CASES` (Save the Customer, text as `[English, Arabic]`), `SKILL_LINKS` (which role and achievement each skill points to; positions follow `XP`) `STUDY` (KANZ case study), `CALC` (churn calculator defaults) and `READERS` ("Who is reading?" routes and the WhatsApp message for each).
- **Music**: replace `assets/audio/karim-universe-soundtrack.mp3` (same name). If missing, the player shows UNAVAILABLE and nothing else breaks. Music never autoplays, is only downloaded when played, and pauses while a video plays.
- **Videos**: edit the `VIDEOS` array. `u` is the YouTube Shorts link (the episode plays inside the page from it) and `p` is the cover image. The files in `previews/` are not used by the page.
- **Photos**: replace `photo-0X.webp`; captions are archival (SHOT 01-05) only.
- **CV**: replace `Karim_Alashry_CV.pdf` in the repo root. It is the only CV file.
- **Social preview**: replace `assets/images/og-cover.jpg` (1200x630).
- **Image weight**: keep scene images as WebP around quality 80 (300-400 KB each).

## Deploy to GitHub Pages
1. New **public** repository (e.g. `karim-portfolio`), no README/.gitignore/license.
2. Upload the *contents* of this folder (so `index.html` sits at the repo root, plus `assets/` and `previews/`).
3. Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.
4. Open `https://<username>.github.io/karim-portfolio/`. All paths are relative.
