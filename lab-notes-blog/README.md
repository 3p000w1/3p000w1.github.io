# Lab Notes / Notes de labo

A bilingual (English / French) Hugo blog, published automatically to GitHub Pages.

- English pages live at the root (`/`), French pages under `/fr/`.
- A post and its translation are linked automatically when both files have the **same file name**
  (`content/en/posts/my-post.md` and `content/fr/posts/my-post.md`).
- No external theme: the layouts are in `layouts/` and the styles in `assets/css/style.css`.
  Light and dark mode follow the visitor's system setting.

## 1. Publish it (one time)

1. Create a public repository on GitHub named **`USERNAME.github.io`** (your exact username).
2. In `hugo.toml`, replace `USERNAME` in `baseURL` with your username.
3. Push these files to the `main` branch.
4. In the repository: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
5. Every push to `main` now rebuilds and publishes the site (see the **Actions** tab).
   The site appears at `https://USERNAME.github.io/`.

## 2. Preview on your computer

Install Hugo (extended edition, v0.172.1 or newer), then from this folder:

```bash
hugo server -D      # -D also shows drafts
```

Open http://localhost:1313/ (French: http://localhost:1313/fr/).

## 3. Write a new post

```bash
hugo new --kind writeup    content/en/posts/my-project.md
hugo new --kind writeup-fr content/fr/posts/my-project.md
```

Both files start from the write-up structure (Overview, Why, Environment, Before, Procedure,
After, Verification, Problems and Fixes, Lessons Learned). They start as `draft: true`:
change it to `draft: false` when the post is ready to go live.

Images: put them next to the post by turning it into a folder
(`content/en/posts/my-project/index.md` plus `photo.jpg`), then write `![Description](photo.jpg)`.
Blur serial numbers and remove personal details before publishing.

## 4. What to edit

| File | What it controls |
|---|---|
| `hugo.toml` | Site titles, descriptions, author, menus |
| `content/en/_index.md`, `content/fr/_index.md` | Home page introduction |
| `content/en/about.md`, `content/fr/about.md` | About page |
| `content/*/posts/` | Posts |
| `assets/css/style.css` | Colours, fonts, spacing |
| `i18n/en.toml`, `i18n/fr.toml` | Interface words ("Read more", "Recent posts"…) |

The first post, `home-server-ssd-upgrade.md`, is already in both languages as a draft,
with the facts filled in and the prose left for you.
