# Viedda Journal — Blog Setup Guide

## What this is
A Jekyll-powered blog hosted free on GitHub Pages. No servers. No costs. Posts are written in plain text (Markdown) and publish automatically when pushed to GitHub.

---

## First-time setup

### 1. Install Ruby and Jekyll (only once)
On Mac:
```bash
brew install ruby
gem install jekyll bundler
```
On Windows: use [RubyInstaller](https://rubyinstaller.org/) and install Ruby + Devkit.

### 2. Install dependencies
In your blog folder:
```bash
bundle install
```

### 3. Preview locally
```bash
bundle exec jekyll serve
```
Then open [http://localhost:4000](http://localhost:4000) in your browser.

---

## Add your logo images
Place your logo files inside `/assets/images/`:
- `viedda-lockup-transparent.png` — full lockup (footer)
- `viedda-icon-Gold.png` — monogram (nav favicon)
- `viedda-wordmark-Gold.png` — wordmark (nav)

---

## Publishing on GitHub Pages

### 1. Create a GitHub repository named exactly:
```
your-username.github.io
```

### 2. Push your files:
```bash
git init
git add .
git commit -m "Launch Viedda Journal"
git remote add origin https://github.com/your-username/your-username.github.io.git
git push -u origin main
```

### 3. Enable GitHub Pages
- Go to your repo → Settings → Pages
- Source: Deploy from branch → `main` → `/ (root)`
- Save. Your blog will be live at `https://your-username.github.io`

---

## How to write a new post

1. Create a new file in `_posts/` named exactly like this:
   ```
   YYYY-MM-DD-your-post-title.md
   ```
   Example: `2026-06-01-edge-painting-guide.md`

2. Paste this at the top of the file (the "front matter"):
   ```yaml
   ---
   layout: post
   title: "Your Post Title Here"
   date: 2026-06-01
   category: Craft
   read_time: 5
   excerpt: "One sentence describing the post."
   ---
   ```
   Categories you can use: `Craft`, `Materials`, `Behind the Brand`, `Journal`

3. Write your post below the `---` in plain Markdown:
   ```markdown
   This is a paragraph.

   ## This is a heading

   **This word is bold.** *This is italic.*

   > This is a pull quote — great for memorable lines.
   ```

4. Save the file and push to GitHub:
   ```bash
   git add .
   git commit -m "New post: your title"
   git push
   ```
   Your post will appear on the site within ~1 minute.

---

## Folder structure
```
viedda-blog/
├── _config.yml        ← Site settings (title, description)
├── _layouts/          ← Page templates (don't touch unless customizing)
├── _posts/            ← YOUR BLOG POSTS GO HERE
├── assets/
│   ├── css/           ← Styles (main.scss)
│   └── images/        ← Your logo files go here
├── index.md           ← Homepage
├── about.md           ← About page
└── craft.md           ← Craft category page
```

---

## Tips
- The most recent post always appears as the large featured card at the top.
- Post dates in filenames control the order — newer dates appear first.
- You can add `published: false` to your front matter to write a draft without it going live.
- Images in posts: put them in `/assets/images/` and reference as `![alt text](/assets/images/filename.jpg)`
