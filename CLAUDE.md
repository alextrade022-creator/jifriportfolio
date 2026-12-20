# Jifri portfolio website

Single-page portfolio for Muhammed Jifri (HR Consultant & Business Operations Expert; Founder of Edu Solve, Skill Fly, Edu Dot). Shared with prospective business collaborators.

## Structure
- `index.html` — home page (HTML + inline CSS, no build step). Images in `assets/`.
- `insights/` — blog. `insights/index.html` lists posts (newest first); each post is `insights/<slug>/index.html`, made from `templates/article.html` (fill every `{{...}}`, BlogPosting JSON-LD). Inner pages use `assets/page.css` (bump `?v=` when it changes).
- SEO files: `sitemap.xml` (add every new page with `lastmod`), `robots.txt`, `assets/og-image.jpg` (1200×630 share image). Person JSON-LD lives in the home page `<head>`.
- Sections in order: nav, hero, vision, core expertise, ecosystem, Edu Solve, Skill Fly, Edu Dot, contact CTA, footer.

## Brand
- Edu Solve red `#D1001C` (dark `#9C0015`), Skill Fly indigo `#312783` (dark `#211A5C`, lilac `#8E85E0`), Edu Dot black `#0A0A0A` + red `#E30514`, gold accent `#F0A73C`.
- Fonts: Poppins (display), Inter (body).

## Rules
- Titles: "Founder" of all three (Edu Solve, Skill Fly, Edu Dot). Spell the name "Muhammed Jifri" everywhere. Page title: "Muhammed Jifri – Founder, EduSolve | HR Consultant, Kozhikode"; the home page has one H1, "Muhammed Jifri".
- Positioning: HR consulting + business operations for entrepreneurs; no "HR ecosystem" or school-collaboration wording.
- Contact: WhatsApp +91 73567 41944; Instagram @jifrimuhammed.co (venture handles: @edusolvelearn, @skillflylearn, @edudot.pm).
- Personal profiles (header, footer, Connect section, JSON-LD `sameAs`): https://www.instagram.com/jifrimuhammed.co, https://www.threads.com/@jifrimuhammed.co, https://www.linkedin.com/in/muhammed-jifri-761393340
- SEO: white-hat only (no keyword stuffing, no bought links). Daily routine notes live in `SEO-LOG.md` (not deployed). A scheduled task, "Daily SEO routine", runs every day at 6:44 IST in the `jifriportfolio` cloud environment (allows jifrimuhammed.com): about 10 minutes of work, one improvement per run.
- Brand sections use a single centered column. Keep Vision/Expertise styling consistent with them.

## Run
Open `index.html` in a browser, or `python3 -m http.server` in this folder.

## Deploy
- Every push to `main` uploads the site to Hostinger (jifrimuhammed.com) via `.github/workflows/deploy-hostinger.yml` (FTP secrets `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`).
- The owner has asked that edits they request go live without a pull request: commit on the working branch, push it, then push the same commits to `main` (fast-forward) and check the "Deploy to Hostinger" run. The workflow already retries the upload up to 3 times; if the run still fails, re-run the failed job once.
- Rebuild `jifri-website-hostinger.zip` (index.html, .htaccess, favicon.ico, site.webmanifest, robots.txt, sitemap.xml, insights/, assets/) when site files change.
