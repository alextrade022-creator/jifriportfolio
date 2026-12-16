# Jifri portfolio website

Single-page portfolio for Muhammed Jifri (HR Consultant & Business Operations Expert; Founder of Edu Solve, Skill Fly, Edu Dot). Shared with prospective business collaborators.

## Structure
- `index.html` — whole site (HTML + CSS in one file, no build step). Images in `assets/`.
- Sections in order: nav, hero, vision, core expertise, ecosystem, Edu Solve, Skill Fly, Edu Dot, contact CTA, footer.

## Brand
- Edu Solve red `#D1001C` (dark `#9C0015`), Skill Fly indigo `#312783` (dark `#211A5C`, lilac `#8E85E0`), Edu Dot black `#0A0A0A` + red `#E30514`, gold accent `#F0A73C`.
- Fonts: Poppins (display), Inter (body).

## Rules
- Titles: Founder & CCO for Edu Solve; "Founder" only (HR consulting focus) for Skill Fly and Edu Dot.
- Positioning: HR consulting + business operations for entrepreneurs; no "HR ecosystem" or school-collaboration wording.
- Contact: WhatsApp +91 73567 41944; Instagram @jifri.edusolve (venture handles: @edusolvelearn, @skillflylearn, @edudot.pm).
- Brand sections use a single centered column. Keep Vision/Expertise styling consistent with them.

## Run
Open `index.html` in a browser, or `python3 -m http.server` in this folder.

## Deploy
- Every push to `main` uploads the site to Hostinger (jifrimuhammed.com) via `.github/workflows/deploy-hostinger.yml` (FTP secrets `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`).
- The owner has asked that edits they request go live without a pull request: commit on the working branch, push it, then push the same commits to `main` (fast-forward) and check the "Deploy to Hostinger" run. The workflow already retries the upload up to 3 times; if the run still fails, re-run the failed job once.
- Rebuild `jifri-website-hostinger.zip` (index.html, .htaccess, favicon.ico, site.webmanifest, assets/) when site files change.
