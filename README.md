# Everything a Solutions Engineer needs to know about GitHub Enterprise

A friendly, learn-as-you-go course on **GitHub Enterprise** for Solutions
Engineers and anyone new to it: licensing, billing and budgets, identity and
IdPs, roles, policies, GitHub Advanced Security, Actions, Copilot, audit,
GitHub Enterprise Server and migrations.

**Web edition (shareable link): <https://sueslam.github.io/GHEnterprise101/>**

Opens in any browser on any device. No sign-in, no install, no server.

- 15 modules · 59 bite-sized lessons · 54 quiz questions
- 18 interactive diagrams and screenshots from GitHub Docs
- Flashcards, a quiz arena, a glossary and a cheat sheet
- A **What's new** page that maps the GitHub Changelog to the lessons it affects

Everything here is public learning material built from public sources. It
contains no company-internal, customer or account data. Prices are list prices
for learning, so always confirm with current GitHub pricing. The lesson facts
were last checked on 2026-12-03.

## Your learning progress

- The web edition stores progress (completed lessons, quiz answers, known
  flashcards, last page, theme) in your browser's `localStorage` under the key
  `ghe-academy-progress`. It is anonymous and per device and browser.
- Nothing is sent anywhere: there are no accounts, cookies, analytics or
  tracking, and the site is static files only. Progress does not sync between
  devices.
- **Reset** (under the progress bar in the sidebar) clears it after you confirm.
  Clearing your browser's site data also removes it.
- The site only makes requests to its own host. Links to docs.github.com,
  github.blog and github.com open only when you click them.
- The *Ask Copilot* box appears only inside the GitHub Copilot app canvas. It is
  hidden in the browser edition.

## Public sources

| What | Source | License |
|---|---|---|
| Lessons, diagrams, app | Based on [RizzosDemoOrg/ghe-academy](https://github.com/RizzosDemoOrg/ghe-academy) v1.1.6 (public) | See note below |
| Screenshots (40 images) | [GitHub Docs](https://docs.github.com), byte-identical to files in [github/docs](https://github.com/github/docs) | CC BY 4.0 |
| Changelog snapshot | [GitHub Changelog RSS](https://github.blog/changelog/feed/) | Public feed |
| Icons | [Primer Octicons](https://primer.style/octicons) (`ui/OCTICONS-LICENSE.txt`) | MIT |
| Typeface | [Mona Sans](https://github.com/github/mona-sans) (`ui/fonts/OFL.txt`) | SIL OFL 1.1 |

**Attribution and license note.** This repository is a republished copy of the
upstream GHE Academy, adapted to this project: links, Pages address and update
source now point here, and the gist install option was removed (see
[CHANGELOG.md](CHANGELOG.md)). The upstream repository publishes no `LICENSE`
file, so this repository adds none and claims no ownership of the upstream
lessons. If you are the upstream owner and want something changed or removed,
please open an issue.

## Install it in the GitHub Copilot app (optional)

The same course also runs as a canvas in the GitHub Copilot app, with progress
saved to a local file. It is not needed for the web edition.

Paste this into any Copilot chat:

> Install the Copilot canvas extension from https://github.com/sueslam/GHEnterprise101/tree/main (name it ghe-academy), then open the ghe-academy canvas.

Or install the release zip (created by the **Release** workflow):

```bash
mkdir -p ~/.copilot/extensions && curl -fsSL https://github.com/sueslam/GHEnterprise101/releases/latest/download/ghe-academy.zip -o /tmp/ghe-academy.zip && unzip -oq /tmp/ghe-academy.zip -d ~/.copilot/extensions
```

```powershell
$d = "$HOME\.copilot\extensions"; New-Item -ItemType Directory -Force $d | Out-Null; Invoke-WebRequest https://github.com/sueslam/GHEnterprise101/releases/latest/download/ghe-academy.zip -OutFile "$env:TEMP\ghe-academy.zip"; Expand-Archive -Force "$env:TEMP\ghe-academy.zip" $d
```

Then ask Copilot to **reload extensions** and open the canvas. In the app,
progress is saved to `~/.copilot/extensions/ghe-academy/artifacts/progress.json`
on your own machine, and installed copies check this repository's `main` branch
for updates. Only install code from sources you trust.

## Publishing the web edition (GitHub Pages)

`.github/workflows/pages.yml` publishes the `ui/` folder. It runs on every push
to `main`, every 6 hours (to refresh the changelog snapshot) and on demand.

1. Make the repository public (GitHub Pages on free plans needs a public repo).
2. Go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Run **Actions → Web edition → Run workflow** (or push to `main`).

The site is then served at <https://sueslam.github.io/GHEnterprise101/>. All
asset paths are relative, so it works under the `/GHEnterprise101/` project path.

## Develop

```bash
node scripts/validate.mjs          # lessons, quizzes, screenshots, diagrams
node scripts/build-manifest.mjs    # refresh file hashes (add --bump/--notes to release)
node scripts/package.mjs           # dist/ghe-academy.zip
node scripts/fetch-feed.mjs        # refresh ui/data/feed.json
```

Content lives in `ui/content/*.mjs` and interactive diagrams in
`ui/diagrams.js`. The canvas wiring is in `extension.mjs`. See
[MAINTAINING.md](MAINTAINING.md) for the manual refresh playbook. There is no
automated weekly lesson refresh configured for this repository.
