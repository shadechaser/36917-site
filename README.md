# 36917.me — Jekyll Site

Personal literary and creative site by Jerry Mesner, hosted on GitHub Pages. Replaces the old Squarespace site.

The name comes from numerology — 369 as a life number, 17 as a favorite number.

## Design: "The Notebook"

Sparse, literary, minimal color. Near-black ink on warm off-white paper.

- **Body / literary content:** EB Garamond
- **UI chrome, dates, metadata:** DM Mono
- Colors (in `assets/css/main.css`): ink `#111110`, rules `#b8b6b0`, mid-tone `#4a4a47`, accent `#333331`
- Mobile font bumps kick in under 600px width

## Setup

```
cd C:\Users\jerry\Documents\36917-site
bundle exec jekyll serve
```

Or just run `start.bat`. Visit `http://localhost:4000`.

Stack: Jekyll ~4.3, Liquid 4.0.4, kramdown, jekyll-paginate. Ruby lives at `C:\Ruby40-x64`.

`_config.yml` has `kramdown hard_wrap: true` set — if you change this, you need a **full restart** of `start.bat` for it to take effect (not just a page refresh).

## Site Structure

**Writing collections:**
- Prose → `_posts/` (also the main index at `index.html`)
- Haiku → `_haiku/`
- Lyrics → `_lyrics/`
- Yearly Christmas prose → `_xmas/`
- Eulogies → `_eulogies/`

**Making categories:**
- Music → `pages/music.html`, with the mp3s in `assets/audio/` (see "Adding a song" below)
- Art → `art.html` — auto-generates a gallery grid from every image dropped into `assets/images/art/` via a `site.static_files` Liquid loop, with an EB Garamond lightbox. **No HTML edits needed** — just add images (lowercase, hyphen-separated names, optional numeric prefix to control order).

**Standalone:**
- `/it-could-only-ever-be-this/` — a self-contained interactive HTML piece, linked from the hero mandala and the footer.

### Adding a post

Create a file in the right collection folder, named `YYYY-MM-DD-post-slug.md`:

```yaml
---
title: "Your Post Title"
date: 2026-01-01
layout: post
category: prose
---

Your content here in Markdown.
```

**For poems/verse:** add `style: verse` to the front matter. This triggers JS in `_layouts/post.html` that wraps each line in a `.vline` span with a hanging indent — so a line that wraps because the browser forced it reads differently from an intentional line break. All 211 existing posts already have this set.

#### Enjambment & lineation — what `style: verse` is actually protecting

Two terms worth knowing, since they're the whole reason this fix exists:

- **Lineation** — where the poet chooses to end one line and start the next. This is a deliberate choice, not just "however much fits on the screen."
- **Enjambment** — when a sentence or phrase runs past the end of a line with no natural pause (no punctuation, no grammatical stop), spilling into the next line. The opposite is an **end-stopped line**, where the line break lands on a natural pause (a period, comma, etc).

The problem: a browser doesn't know the difference between the poet's intentional line break (lineation) and its own forced wrap (because the line ran out of room on a phone screen, say). Without help, both just look like "the text went to a new line" — which flattens the enjambment and makes it unreadable as verse.

**How `style: verse` turns this on:**
- With `style: verse` set → each authored line gets wrapped in a `.vline` span with hanging-indent CSS. If the browser has to wrap that line again (because it's too long for the screen), the wrapped part indents — so you can visually tell "this is still the same line, just spilling over" apart from "this is a new line the poet chose to start."
- Without `style: verse` → none of this happens. Kramdown just renders the hard breaks as normal, and the browser wraps long lines flush to the left margin like ordinary prose. Enjambment and lineation both get visually erased — a wrapped line looks identical to an intentional new line.

Bottom line: turn `style: verse` **on** for anything where line breaks are doing intentional work (poems, lyrics, verse-y prose). Leave it **off** for regular prose paragraphs, where you don't want hanging indents.

### Adding a song (mp3 + text)

**1. Put the mp3 in the audio folder**

```
C:\Users\jerry\Documents\36917-site\assets\audio\
```

Copy it there, don't move it, so the original stays put. Each file must be under 100 MB. Anything pushed is public and downloadable.

**2. Add the song to the music page**

Open this in VS Code:

```
C:\Users\jerry\Documents\36917-site\pages\music.html
```

Copy a song block in the list at the top and change it:

```yaml
  - title: "Song Title"
    file: "Song File Name.mp3"
    artist: "Jerry Mesner & Someone Else"
    note: "Text that shows under the song."
```

- `title` and `file` are required. `file` must match the mp3's name exactly, including capitals and spaces.
- `artist` is optional. Leave it out and it says Jerry Mesner.
- `note` is optional. To add text to a song that's already there, just add this line.
- Songs show on the page in the same order as the list.

**Rules, or the page can break:**
- Line things up with spaces, not tabs, exactly like the other songs.
- Keep each note on one line, with double quotes at both ends.
- No double quotes inside the text. Single quotes and apostrophes are fine.
- For a line break inside a note, type `<br>`.

**3. Check it locally**

Run `start.bat`, then open `http://localhost:4000/music/`.

**4. Push it**

Run these one at a time:

```
cd C:\Users\jerry\Documents\36917-site
```

```
git add assets/audio pages/music.html
```

```
git commit -m "add song"
```

```
git push
```

If `git push` says "Everything up-to-date" and the song isn't on the site, the commit step got missed.

## Key Files — "Where Shit Goes"

| File path | What's there |
|---|---|
| `_includes/hero.html` | Sitewide hero tagline ("welcome to 36917 — a delta of the Great River.") + animated mandala SVG (207px), links to `/it-could-only-ever-be-this/` |
| `_includes/header.html` | Two-tier grouped nav (WRITING / MAKING labels with rules, vertical dividers). Mandala does **not** live here — it's in `hero.html`. |
| `_includes/footer.html` | Holds "about," "contact," and an italic link to "it could only ever be this." The duplicate mandala-page link was removed from here. |
| `_includes/sidebar.html` | Collapsible tree nav; expand/collapse state persists via `sessionStorage`. **The `.page-layout` CSS lives here, not in `main.css`** — easy to forget. |
| `_layouts/post.html` | Verse/poetry line-wrap fix (see `style: verse` above) |
| `assets/css/main.css` | Main stylesheet (renamed from `.scss` — plain CSS now, no Sass build step) |
| `_config.yml` | Site config; `hard_wrap: true` for kramdown |
| `index.html` | Prose landing page ("I write a lot of prose..." text under the hero). To change that text, edit the `intro:` field in the front matter block at the top of the file. **Known bug:** YAML double-quote issue — wrap the outer string in single quotes instead of double quotes. |
| `pages/lyrics.html`, `pages/eulogies.html` | Have `intro:` front matter added; actual intro text still pending |
| `pages/music.html` | Music page. The song list (title, file, artist, note) is at the top of the file |
| `_includes/audio-player.html` | The song player: black bar, play/pause, progress, download link. Its CSS and JS live in this file, not in `main.css` |
| `assets/audio/` | The mp3 files |
| `art.html` | Auto-gallery, see above |
| `it-could-only-ever-be-this/index.html` | Standalone interactive piece, clean URL |

### Structural notes
- The `.page-layout` two-column layout caps usable content width at ~740px. True no-wrap for very long lines isn't possible without hiding the sidebar.
- GitHub Pages runs the JS embedded in Jekyll layouts fine — no build step needed for that.

## Known Issues / Outstanding Work

- [ ] **GitHub Pages deploy** — repo `36917-site` created, Git installed/configured, push sequence prepared but not yet executed. Domain is `36917.me`.
- [ ] **Mandala at 207px** — needs checking on narrow/mobile screens for wrapping issues.
- [ ] **Six duplicate post filenames** need resolving:
  - In `_posts/`: `thanks-god`, `compassion`, `all-shall-be-well`, `gibbous-blessing`
  - In `_lyrics/`: `sleep-easy`, `i-dont-know-you`
- [ ] **YAML quote bug** in `index.html` front matter (see above)

## Deploying to GitHub Pages

Already done — site is live at `36917.me`. For reference:

1. Repo: `36917-site` (created under github.com/shadechaser/36917-site)
2. Pushed local `C:\Users\jerry\Documents\36917-site\` to it
3. Repo Settings → Pages → Source: `main` branch, `/ (root)`
4. `36917.me` pointed at GitHub Pages via a `CNAME` file in the repo + DNS records (A records + CNAME) set at Squarespace domain settings

GitHub's docs: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

## Updating the Live Site

Once you've made changes locally — added a post, tweaked CSS, whatever — here's how to push them live:

**1. Check it locally first**
Run `start.bat`, look at `localhost:4000`, make sure it looks right.

**2. Push it up**

Open Command Prompt:

```
cd C:\Users\jerry\Documents\36917-site
```

```
git add .
```

```
git commit -m "describe what you changed"
```

```
git push
```

That's it. `git add .` stages every changed or new file in the whole folder — doesn't matter if it's 1 file or 20. `commit` saves a snapshot with your message. `push` sends it to GitHub, which automatically rebuilds and republishes the live site — usually live within a minute or two.

**Notes:**
- No need to run `git init`, `git remote add`, or `git branch -M main` again — those were one-time setup steps already done.
- If `git` ever comes back as "not recognized" in Command Prompt, close and reopen the Command Prompt window (fixes it 90% of the time), or check that `C:\Program Files\Git\cmd` is still in your system PATH.
- The commit message is just a note to your future self — worth being roughly accurate (e.g. `"add three new prose pieces, fix sidebar css"`) rather than always writing `"update"`.

## Reference

- `36917-locations.txt` — local reference file for site structure
- Chrome DevTools (Ctrl+Shift+M) for mobile preview testing
- VS Code, Alt+Z toggles word wrap
