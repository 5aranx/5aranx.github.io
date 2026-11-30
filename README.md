<div align="center">

# 🖥️ 5aranx.github.io
### Saransh Singh's Developer Portfolio — an Animated Code Wall That Opens into a Neovim-Style Editor

[![HTML5](https://img.shields.io/badge/HTML5-Static_Pages-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_ES_Modules-F7DF1E?style=flat&logo=javascript&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
[![CSS3](https://img.shields.io/badge/CSS3-Custom_Properties-1572B6?style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Node.js](https://img.shields.io/badge/Node.js-Data_Generator-5FA04E?style=flat&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Python](https://img.shields.io/badge/Python-Dev_Server_%7C_Blog_Build-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![GitHub Pages](https://img.shields.io/badge/Hosted_on-GitHub_Pages-222222?style=flat&logo=githubpages&logoColor=white)](https://pages.github.com/)
[![License](https://img.shields.io/badge/License-All_Rights_Reserved-blue.svg)](LICENSE)

<br/>

<p align="center">
  <b>A static, keyboard-first portfolio: an animated wall of code opens into a Neovim-inspired editor for projects, work history, talks and GitHub activity.</b><br/>
  No backend and no runtime dependencies — vanilla ES modules and Canvas 2D behind a same-origin Content-Security-Policy, with all content baked into JSON from a single <code>portfolio.config.json</code>.<br/><br/>
  <a href="https://5aranx.github.io/">Visit the portfolio</a> · <a href="https://5aranx.github.io/site/">Jump to the editor</a>
</p>

</div>

---

## 📌 Executive Summary

The landing page (`index.html` + `glimpse.js`) renders source code from the owner's GitHub repositories onto a canvas, framed like a Neovim buffer with a `NORMAL`-mode status line and a command line. Pressing `Enter` (or the `enter ↩` link) opens **`/site/`**, a Neovim-inspired editor where a wheel of entries — `whoami`, projects, `work/`, `talks/`, `blog/`, `resume/`, `research/`, `contact/`, `more/`, `stack/`, `themes/` — opens into typed terminal sessions with screenshots, a contribution calendar and GitHub statistics. Use `j` and `k` to move, `Enter` to open a selection, and `:theme` to switch colors.

Nothing is computed server-side. `scripts/build-data.mjs` syncs the owner's identity into the HTML/JS and bakes `site/content.json`, `themes.json` and `wall.json` from **`portfolio.config.json`**; with `--fetch-github` it also pulls the contribution calendar, language statistics and code-wall files through the GitHub CLI. Blog posts are written in Markdown under `blog-src/` and compiled to static HTML by `scripts/build-blog.py`. GitHub Pages serves the repository root as-is.

---

## ✨ Site Sections

| Entry | What it shows | Data source |
|---|---|---|
| **Intro** (`/`) | Code wall, `:theme` picker, type-on-the-wall, `enter ↩` | `wall.json`, `wall.txt` |
| **`whoami`** | Bio and profile links, drawn with the year's GitHub contribution count | `about`, `links`, `github-snapshot.json` |
| **Projects** | One buffer per project: summary, stack, screenshot viewer with zoom | `projects`, `site/shots/` |
| **`more/`** | Card grid of secondary projects (`"more": true`) | `projects` |
| **`work/`** | Roles, labs and certifications printed as a `git log` | `work` |
| **`talks/`** | Talks and events with photos | `talks`, `site/photos/` |
| **`blog/` `resume/` `research/` `contact/`** | Post list, résumé PDFs, research focus areas, contact links | `pages` |
| **`stack/`** | Language share across repositories, project tools, site stack with icons | `site/stack.json` |
| **`themes/`** | 8 built-in color schemes: Blackmoney (default), Paper (light), Sora, Circuit, Amber, Indigo, Crimson, Slate | `themes.json` |

Data-source names without a path are keys of `portfolio.config.json`. Every editor entry is deep-linkable as `/site/#<entry>` (for example [`/site/#blog`](https://5aranx.github.io/site/#blog)). Both pages honour `prefers-reduced-motion`, and screens up to 700 px wide switch to a tap-to-open drawer.

---

## ⌨️ Usage

**Intro (`/`)**

| Keys | Action |
|---|---|
| `Enter` | Open the editor (`/site/`) |
| `:` | Theme picker — type to filter, `↑`/`↓`/`Tab` to preview, `Enter` to apply, `Esc` to cancel |
| `↑` `↓` `PgUp` `PgDn` `Home` `End` | Scroll the code panes |
| Any other character | Type onto the wall (`Backspace` deletes, `Esc` ends) |

**Editor (`/site/`)**

| Keys | Action |
|---|---|
| `j` / `k` (`↓` / `↑`) | Move through the entry wheel |
| `l` / `h` (`→` / `←`) | Next / previous screenshot |
| `Enter` | Open the selected entry and focus its buffer |
| `Tab` | Switch focus between the wheel and the buffer |
| Inside a buffer | `j`/`k` scroll a line, `d`/`u` half a page, `g`/`G` top/bottom, `Enter` zoom the screenshot, `h`/`Esc` back to the wheel |

| Command | Effect |
|---|---|
| `:theme` | Open `themes/` |
| `:theme <name>` · `:colorscheme <name>` · `:colo <name>` | Apply a color scheme (prefix match) and remember it in `localStorage` |
| `:e <entry>` · `:edit <entry>` · `:cd <entry>` · `:<entry>` | Open an entry (`:cd ..` returns to the parent) |
| `:git` | Open `stack/` |
| `:q` · `:wq` · `:x` | Return to the intro |

---

## ⚙️ How It Works

```
portfolio.config.json ──► node scripts/build-data.mjs ──┬─► site/content.json      about · projects · work · talks · pages
                                │                       ├─► themes.json + site/assets/themes/*.svg   (8 palettes)
                                │                       ├─► wall.json (theme palettes)
                                │                       └─► identity synced into index.html, site/index.html,
                                │                           favicon.svg, glimpse.js, site/editor.js, site/terminal.js
                                └── --fetch-github (gh api) ─► github-snapshot.json · site/stack.json · site/months.json
                                                               wall.json + wall.txt (code wall)

blog-src/*.md ──► python3 scripts/build-blog.py ──► blog/<slug>/index.html · blog/index.html · sitemap.xml

Browser   /        index.html      + glimpse.js  ◄── wall.json, wall.txt
          /site/   site/index.html + editor.js   ◄── site/content.json, /themes.json, /github-snapshot.json,
                                                     site/stack.json, site/months.json
```

- **Offline mode** (no flags) leaves `github-snapshot.json`, `site/stack.json`, `site/months.json` and the code-wall files untouched. Per-project GitHub metadata in `site/content.json` (stars, last push, commit and file counts) is only filled in by online mode.
- **Online mode** (`--fetch-github`) uses `gh api` (REST + GraphQL): language bytes across up to 80 owned non-fork repositories, the current year's contribution calendar, the top five repositories by commits per month, and the code-wall files (`wallRepos` in the config as `[repo, count]` pairs, otherwise two files from each of the first five owned repositories). Technology icons are fetched from Simple Icons.
- **Optional face layer:** `scripts/build-face.py` (from a short video) and `scripts/build-body.py` (from one photo) generate `face.webm`, `face.mp4` and `face-track.json` for the intro. None are committed, so the intro skips that layer.

---

## 🛡️ Security Model

| Control | Where | Effect |
|---|---|---|
| **Content-Security-Policy** (`<meta>`) | `index.html`, `site/index.html` | `default-src 'none'`; scripts, fonts and `fetch` limited to the same origin (images also allow `data:`/`blob:`); no inline scripts; `base-uri`, `form-action` and `object-src` set to `'none'` |
| **Stricter CSP** | `blog/` pages (from `build-blog.py`), `404.html` | No script sources at all; `no-referrer` |
| **Referrer policy** | Intro and editor | `strict-origin-when-cross-origin` |
| **Frame-busting** | `framebust.js` | `frame-ancestors` cannot be set from a meta tag on GitHub Pages, so framed copies break out or are blanked |
| **Disclosure policy** | `SECURITY.md`, `.well-known/security.txt` | Private reporting channel (RFC 9116 `security.txt`); no public issues for vulnerabilities |
| **Crawler opt-out** | `robots.txt` | Asks AI/data-harvesting crawlers (GPTBot, ClaudeBot, CCBot, Google-Extended, …) not to use the site (honoured voluntarily) |

---

## 🗂️ Repository Structure

```
5aranx.github.io/
├── index.html                  # Intro: canvas code wall, status/command line, :theme, enter ↩
├── glimpse.js / glimpse.css    # Intro renderer (wall, theme picker, type-on-the-wall, keyboard overlay)
├── 404.html                    # "E_NOENT" not-found page linking ~/, /site/, /blog/
├── framebust.js                # Frame-busting script loaded by the intro and editor
├── site/                       # The Neovim-style editor (/site/)
│   ├── index.html              # Editor shell: tabline, entry wheel, buffer, status bar
│   ├── editor.js               # Entry point: data loading, keybindings, :commands, themes, #hash routing
│   ├── wheel.js                # Entry wheel (~/Projects tree)
│   ├── terminal.js             # Typed shell sessions, screenshot viewer, contribution calendar
│   ├── archive.js              # Card grids for more/, talks/ and themes/
│   ├── lightbox.js / xray.js   # Image zoom and screenshot x-ray effect
│   ├── watch.js / worm.js      # Desk overlay mirroring key presses; optional "worm" (status-bar toggle)
│   ├── blueprint.js / family.js / bar.js / tip.js   # whoami illustration, status bar, tooltips
│   ├── editor.css              # Editor styles
│   ├── content.json            # Generated from portfolio.config.json
│   ├── stack.json / months.json   # Generated GitHub language stack and monthly top repositories
│   ├── assets/themes/          # 8 generated theme thumbnails (SVG)
│   ├── shots/                  # 14 project screenshots (WebP) + 1 logo (PNG)
│   └── photos/                 # 3 talk photos (WebP)
├── intros/shared/              # Shared frame CSS, helpers (common.js), Instrument Serif Italic
├── blog-src/                   # 4 Markdown posts with front matter (title, description, date, tags)
├── blog/                       # Generated HTML for each post + index
├── resumes/                    # 3 résumé PDFs: security, embedded, networking tracks
├── scripts/
│   ├── build-data.mjs          # Config → HTML/JS identity + JSON (--fetch-github for live GitHub data)
│   ├── build-blog.py           # blog-src/*.md → blog/ + sitemap.xml
│   ├── build-face.py           # Optional intro face layer from a short video (OpenCV + ffmpeg)
│   └── build-body.py           # Optional intro figure layer from one photo (OpenCV + MediaPipe + ffmpeg)
├── portfolio.config.json       # Single source of truth: identity, about, links, work, projects, talks, pages
├── wall.json / wall.txt        # Code-wall files and theme palettes (generated)
├── themes.json                 # Built-in color schemes (generated)
├── github-snapshot.json        # Contribution calendar, stars and followers snapshot (generated)
├── assets/                     # 3 self-hosted fonts + the template's demo media (demo.gif/.mp4, preview-*.png)
├── favicon.svg / og.png        # Brand mark and Open Graph image
├── logo-avatar.png / logo-mark.png   # Avatar and logo artwork
├── serve.py                    # No-cache local dev server (127.0.0.1, default port 8767)
├── AI_PROMPT.md                # One-prompt instructions for personalising the template with an AI assistant
├── robots.txt / sitemap.xml    # Crawler rules and sitemap
├── .well-known/security.txt    # Vulnerability-reporting contact
├── SECURITY.md                 # Security policy
├── .nojekyll                   # Serve files as-is on GitHub Pages (no Jekyll)
└── LICENSE                     # All rights reserved
```

---

## 🚀 Quick Start Guide

### 1. Run Locally

Requires Git and Python 3. Pages use root-absolute paths (`/site/`, `/intros/shared/…`) and `fetch()` their JSON, so serve the repository root over HTTP instead of opening files from disk.

```bash
git clone https://github.com/5aranx/5aranx.github.io.git
cd 5aranx.github.io
python3 serve.py            # optional port: python3 serve.py 9000
```

Open **`http://localhost:8767/`** for the intro or **`http://localhost:8767/site/`** to browse the editor directly. `serve.py` sends `Cache-Control: no-store`, so regenerated JSON is never served stale.

### 2. Update Portfolio Content

Edit `portfolio.config.json` to change the bio, links, work history, projects, talks or the `blog/` `resume/` `research/` `contact/` pages. For a project screenshot, place the image in `site/shots/` and reference it as `shots/filename.png` in the project's `shots` list. Then apply the changes from the repository root with Node.js:

```bash
node scripts/build-data.mjs
```

### 3. Refresh GitHub Data

To also refresh repositories, language statistics, the contribution calendar and the code wall, sign in to the GitHub CLI and run the generator with GitHub fetching enabled (it uses Node's built-in `fetch`, available from Node.js 18):

```bash
gh auth login
node scripts/build-data.mjs --fetch-github
```

### 4. Rebuild the Blog

Add or edit a post in `blog-src/`, then regenerate the static pages and `sitemap.xml` (needs the Python `markdown` package). The `blog/` entry inside the editor is listed from `pages` in `portfolio.config.json`, so add new posts there as well.

```bash
python3 scripts/build-blog.py
```

### 5. Publish

Preview the result locally, then commit the updated config and generated files together. GitHub Pages serves the repository root directly at **https://5aranx.github.io/** — no build command.

---

## 🙏 Acknowledgements

- **Front-end template** — the page layout, styling, animations and front-end code are derived from a third-party Neovim-style portfolio template and remain the property of their original author (see [LICENSE](LICENSE)). The demo media kept in `assets/` (`demo.gif`, `demo.mp4`, `preview-*.png`) come from that template and show it running on another site, not this one. `scripts/build-face.py` notes that the intro's face layer was reverse-engineered from hancore.dev.
- **Fonts** (self-hosted, SIL Open Font License 1.1) — [Archivo](https://github.com/Omnibus-Type/Archivo) by Omnibus-Type, [Instrument Serif](https://github.com/Instrument/instrument-serif) by the Instrument Serif Project Authors, and [IBM Plex Mono](https://github.com/IBM/plex) by IBM.
- **[Simple Icons](https://simpleicons.org/)** — technology icons baked into `site/stack.json` by `build-data.mjs`.
- **[GitHub CLI](https://cli.github.com/)** — source of the GitHub statistics, contribution calendar and code wall.

---

## 📄 License

Copyright © 2026 Saransh Singh. **All rights reserved** — this is not an open-source license. The original content (text, blog posts, projects, résumés, images and branding) may be viewed but not copied, redistributed, republished, modified or used for any purpose, including training machine-learning models, without prior written permission. Third-party material is not covered: the template-derived layout, styling, animations and front-end code remain their original author's property, and fonts keep their own licenses. See the [LICENSE](LICENSE) file for the full terms.

---

<div align="center">
  <sub>Security from silicon to software.</sub><br/>
  <b>Made by Saransh Singh</b>
</div>
