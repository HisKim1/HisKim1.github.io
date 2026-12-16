# Repository Guidelines

This is the canonical instruction file for coding agents in this repository. `CLAUDE.md` is a symbolic link to this file.

## Project Overview

This repository is a pure static portfolio served by GitHub Pages. There is no build system, package manager, linter, or automated test runner. `autotester.py` is unrelated to the website and should not be treated as part of the portfolio build.

## Architecture & Project Structure

### Entry point

`index.html` is the single HTML shell. It defines the sidebar, section mount points, dot navigation, theme toggle, and script/style includes. It loads `css/style.css`, which imports `css/research.css`, and then loads `js/main.js`.

### Runtime

`js/main.js` fetches the JSON data in parallel on `DOMContentLoaded` and renders the home, education, research, projects, teaching, and Beyond the Lab sections. It also manages the theme toggle, keyword overlay, education accordion, dot navigation, scroll reveal, scroll-linked background, and Lenis/fallback smooth scrolling.

### Editable data

| File | Purpose |
| --- | --- |
| `data/home.json` | Sidebar profile image, name, keywords, headline, and summary |
| `data/education.json` | Education cards and extracurricular accordion |
| `data/projects.json` | Project cards |
| `data/teaching.json` | Teaching cards |
| `data/research.json` | Publications, conferences, recent updates, and experience |
| `data/beyond.json` | Beyond the Lab intro and gallery media filenames |

### Styles and assets

General styles live in `css/style.css`; research-specific styles live in `css/research.css`. Runtime images and videos live in `images/`. Gallery files must be listed in `data/beyond.json`, while project and profile images are referenced directly from their JSON files.

## Development Commands

Serve the site over HTTP for local preview because `fetch()` calls to `data/*.json` do not work reliably from `file://`:

```bash
python -m http.server 8080
# or
npx serve .
```

Then open `http://localhost:8080`.

Validate any edited JSON before previewing:

```bash
python -m json.tool data/projects.json
```

Replace the filename with the JSON file you changed.

## Coding Conventions

- Use two-space indentation in HTML, CSS, JavaScript, and JSON.
- Keep content changes in `data/*.json` whenever possible.
- Keep visual and layout changes in `css/style.css` or `css/research.css`.
- Keep rendering and interaction changes in `js/main.js`.
- Use descriptive, action-oriented JavaScript function names, following existing names such as `fetchAppData`, `renderAppContent`, and `setupKeywordTooltips`.
- Use lowercase kebab-case CSS classes, such as `.section-glass-panel` and `.theme-toggle`.
- Publications and conferences are sorted by `year` and optional `month`.
- Education and experience `period` fields may use `timeline | chip label`.
- Primary-author highlighting is controlled by `PRIMARY_NAME_PATTERN` in `js/main.js`.

## Testing Guidelines

No automated tests are configured. For website changes, manually verify the affected sections through a local HTTP server. Check light and dark themes, desktop and mobile widths, navigation dots, section rendering, and browser console errors. For data edits, validate JSON syntax before previewing.

## Commit & Pull Request Guidelines

Use short, direct commit messages, with a concise prefix when useful, such as `docs: add contributor guide` or `UI polish: adjust mobile sidebar spacing`. Pull requests should include a brief summary, changed files or sections, manual validation steps, linked issues when applicable, and screenshots for visible UI changes.

## Security & Configuration

Do not commit secrets, SSH keys, generated logs, or local configuration. Be cautious when editing CDN links in `index.html`; changes to Font Awesome, Lenis, or font sources can affect production GitHub Pages rendering.
