# Elia Benveniste — personal website

Source of my research website: **https://eliabenv.github.io/elia-benveniste-website/**

It is built with [GitHub Pages](https://pages.github.com/) + [Jekyll](https://jekyllrb.com/),
using the *Minimal* theme by [orderedlist](https://github.com/orderedlist).
(This README is not published on the site.)

---

## How it works (2-minute version)

GitHub Pages watches the **`gh-pages` branch** of this repository. Every time you push
(or edit a file on github.com), GitHub runs **Jekyll**, a tool that turns the Markdown and
YAML files below into HTML pages, and publishes the result. It takes ~1 minute.
You can watch progress under the repository's **Actions** tab.

```
_config.yml            ← sidebar: name, positions, menu, emails, links
_data/papers.yml       ← ALL papers on the Research page (titles, coauthors, abstracts…)
_data/coauthors.yml    ← coauthor name → website (names become links automatically)
index.md               ← Home page (About me, "Next presentations" box)
research.md            ← Research page (just pulls from _data/papers.yml)
teaching.md            ← Teaching page
*.pdf                  ← CV, papers, syllabi (served at .../elia-benveniste-website/<name>.pdf)
images/                ← pictures (e.g. a profile photo)

_layouts/default.html  ← page frame (sidebar + content). Rarely needs changes.
_includes/paper-list.html ← how one paper is displayed. Rarely needs changes.
assets/css/style.scss  ← colors and spacing on top of the theme.
```

Files/folders starting with `_` are Jekyll "machinery" and are not published as-is.
`.md` files are pages: the block between the two `---` lines at the top
(the *front matter*) tells Jekyll which layout to use and what the page is called.

---

## Common tasks

### Update the CV or a paper PDF
Replace the file **keeping the same name** (e.g. `BenvenisteCV.pdf`). Links everywhere stay valid.

### Add a new paper
1. Upload the PDF to the repository root (e.g. `my_new_paper.pdf`).
2. In `_data/papers.yml`, copy the template at the top of the file into the right list
   (`publications`, `working_papers`, `work_in_progress`, `policy`) and fill it in.
3. If there are new coauthors, add them to `_data/coauthors.yml`.

When a working paper gets published, just *move* its block from `working_papers:` to
`publications:` and update `venue:` (e.g. `venue: "*American Economic Review*, 117(3), 2027"`).
Note that an empty list is written `publications: []`; once you add a paper, remove the `[]`.

### Update "Next presentations"
Edit the `<div class="news">` block at the top of `index.md`.

### Add a page to the menu
1. Create e.g. `data.md` with this front matter, then write Markdown below it:
   ```
   ---
   layout: default
   title: Data
   permalink: /data/
   ---
   ```
2. Add `- title: Data` / `url: /data/` to `navigation:` in `_config.yml`.

### Add a profile photo
Put the image in `images/` (e.g. `images/profile.jpg`) and uncomment `photo:` in `_config.yml`.

### Change colors
Edit the three color variables at the top of section 2 in `assets/css/style.scss`.

---

## Two ways to make edits

### A) Quick edits directly on github.com (no software needed)
1. Open the repository on GitHub and switch the branch selector to **`gh-pages`**.
2. Click a file (e.g. `_data/papers.yml`) → pencil icon ✏️ → edit → **Commit changes**.
3. To upload a PDF: **Add file → Upload files** (make sure you are on `gh-pages`).

### B) Edit on your computer with git (better for bigger changes)
The everyday loop, from inside this folder in the Terminal:

```bash
git pull                     # 1. get the latest version (in case you edited on github.com)
# 2. edit files in your editor…
git status                   # 3. see what changed
git add -A                   # 4. stage all changes
git commit -m "Add new paper" # 5. save a snapshot with a message
git push                     # 6. upload → the site rebuilds in ~1 minute
```

If something goes wrong, nothing is lost: every commit is a snapshot you can return to
(see the repository's commit history on GitHub).

---

## Optional: preview the site on your computer before pushing

Needs a recent Ruby (macOS's built-in Ruby is too old). One-time setup with Homebrew:

```bash
brew install ruby
echo 'export PATH="/opt/homebrew/opt/ruby/bin:$PATH"' >> ~/.zshrc   # Intel Macs: /usr/local/opt/ruby/bin
# open a new Terminal window, then:
gem install --user-install jekyll jekyll-seo-tag jekyll-theme-minimal webrick
```

Then, from this folder:

```bash
jekyll serve
```

and open http://127.0.0.1:4000/elia-benveniste-website/ . The page refreshes when you save a
file (except `_config.yml`: stop with Ctrl-C and run `jekyll serve` again).
If `jekyll` is "not found", run it via its full path: `$(ruby -e 'print Gem.user_dir')/bin/jekyll serve`.

---

## Troubleshooting

- **Site didn't change after a push** — check the **Actions** tab: a red ✗ means the build
  failed; click it to see the error (usually a YAML indentation or quoting mistake in
  `_data/papers.yml`). Also try a hard refresh (Cmd-Shift-R).
- **YAML rules of thumb** — indent with spaces (never tabs), keep items in a list aligned,
  and put text containing `: ` or starting with `*`, `[` or `"` inside double quotes.
- **GitHub Pages settings** — repository **Settings → Pages**: *Source* = "Deploy from a branch",
  branch = `gh-pages`, folder = `/ (root)`.
