# Nathan Salazar — Resume Website

A one-page, static personal resume site: plain HTML, CSS and a few lines of vanilla JavaScript. No framework, no build step, no tracking.

## What the site is

- A web version of my resume, designed to read like a clean printed resume on a centered "paper" card.
- Section order on the site: Professional Summary, Education & Certifications, Professional Experience, Projects, Technical Skills, Leadership & Process. Education and work experience come first so a visitor sees the degree and professional work before the project detail; the master resume keeps Skills and Projects first for ATS keyword matching.
- Has a light/dark theme toggle and a "Print / Save as PDF" button that produces an ATS-friendly PDF.
- Works offline: if Google Fonts can't load, it falls back to Georgia and the system sans-serif font.

## How the files fit together

- `index.html` — all the resume content as semantic HTML, plus page metadata (description, Open Graph tags, JSON-LD for search engines) and an inline "NS" favicon.
- `styles.css` — the whole look: theme colours as CSS variables, the card layout, mobile rules, and a print stylesheet.
- `script.js` — two small jobs: the light/dark toggle (remembered in `localStorage`) and the print button.
- `.gitignore` — keeps secrets (`.env`) and OS/editor clutter out of git.
- A tiny inline script in `<head>` sets the theme before the page draws, so there is no white flash in dark mode.

## Thought process

- Started from a reference resume site I liked and kept its format (grey page, white card, serif headings, small grey dates) but wrote my own implementation.
- Content first: the page is a faithful copy of my master resume, not a new version of it. No new facts, metrics or tools were added for the web.
- Built for three readers at once: a recruiter skimming on a phone, an applicant tracking system (ATS) parsing text, and a hiring manager who prints it.
- Kept it small enough to understand completely: three files I can explain line by line, nothing hidden in a framework.

## Key design decisions and why

- **Static site, no build step**
  - A resume doesn't need a server or a framework; static files load instantly and are free to host.
  - Nothing to install or update, and no dependency vulnerabilities to patch.
  - Anyone can open `index.html` and see exactly what ships.

- **Single-column, semantic HTML for ATS and accessibility**
  - One `<h1>` (my name), `<h2>` for each section, `<h3>` for each job/project, real `<ul><li>` bullets, inside `<header>`, `<main>` and `<footer>`.
  - All text is real text (no images of text), and the reading order in the code matches what you see, so parsers and screen readers get it in the right order.
  - Skills use a definition list (category, then items), which stacks cleanly on narrow screens.
  - Tool lists show as small "chips" on screen but are still a plain list underneath, and print as one comma-separated line.

- **Theme via CSS custom properties**
  - Every colour is a variable; dark mode just swaps the variable values with `data-theme="dark"` on `<html>`.
  - The first visit follows the device's light/dark setting; clicking the toggle saves the choice in `localStorage`.
  - Colours were chosen to meet WCAG AA contrast in both themes. The toggle is a real `<button>` with an `aria-label` and a visible focus ring for keyboard users.

- **Print stylesheet as the PDF path**
  - Instead of maintaining a separate PDF, the browser's "Save as PDF" turns the page into one.
  - In print: white background, black text, no card shadow or buttons, uncoloured links, 10.5pt body, 0.6in margins, and entries kept from splitting across pages.
  - The result looks like a plain ATS-style resume.

- **Why no phone or chatbot**
  - A phone number on a public page attracts scrapers and spam; recruiters can reach me by the email in the header, through GitHub, or LinkedIn once added.
  - A marked comment in the header shows exactly where to add LinkedIn later.
  - No chatbot, analytics or third-party scripts: nothing tracks visitors, and there's no risk of a bot making claims my resume doesn't.
  - The only external request is the Google Fonts stylesheet, and the page works without it.

- **Content mirrored from the vault's master resume**
  - Single source of truth: `master-resume.md` in my private notes.
  - Same sections and same bullet wording (only the section order differs), so the site never disagrees with the resume I send out.
  - Only intentional differences: no phone/LinkedIn in the header, GitHub shown as a link, each project title carries a link to its public GitHub repo, and the section order differs.

## How to update the content

1. Edit the master resume first (`master-resume.md` in my private notes).
2. Open `index.html` and make the same change in the matching section (each job/project is an `<article class="entry">`).
3. If skills changed, also update the `knowsAbout` list in the JSON-LD block in `<head>`.
4. Preview locally (below), check light mode, dark mode, a narrow window, and Print preview.

## Preview locally

From inside the project folder:

```bash
cd ~/projects/nathan-resume-site
python3 -m http.server 8000
```

- Open <http://localhost:8000> in a browser.
- Success looks like: the resume card appears, the moon/sun button switches themes, and "Print / Save as PDF" opens the print dialog with a plain black-and-white resume.
- Stop the server with `Ctrl+C`.
- (On Windows, use `python -m http.server 8000` if `python3` isn't found.)

## Hosting later (free): GitHub Pages — NOT DONE YET

These steps are a plan for later; nothing has been published.

1. On github.com, create a new **public** repository named `nathan-resume-site` (no README, no .gitignore — this folder already has them).
2. In the project folder, put the files under git:
   ```bash
   cd ~/projects/nathan-resume-site
   git init
   git add .
   git commit -m "Add static resume website"
   git branch -M main
   ```
   Success: `git log --oneline` shows one commit.
3. Connect the folder to GitHub and upload it:
   ```bash
   git remote add origin https://github.com/nathansalzr/nathan-resume-site.git
   git push -u origin main
   ```
   Success: the files appear on the repo page on github.com.
4. On github.com: repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**, Branch: `main`, Folder: `/ (root)`, then **Save**.
5. Wait 1–2 minutes and open `https://nathansalzr.github.io/nathan-resume-site/`.
   Success: the same page you saw locally, served over HTTPS. Later edits go on a branch, get merged into `main`, and Pages redeploys automatically.
