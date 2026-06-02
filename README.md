# vibes

Personal newsletters, blog posts, and ideas.

**Live site:** https://amitse.github.io/vibes

---

A minimal dark-themed static site for writing — newsletter issues, essays, and other long-form content.

## Structure

```
index.html          # Homepage
posts/              # Blog posts (add as .html files)
.github/workflows/  # GitHub Actions → Pages deployment
```

## Adding a post

1. Create `posts/my-post.html` (or convert markdown to HTML)
2. Link it from `index.html` in the Writing section
3. Push to `main` — GitHub Actions deploys automatically

## Tech

Vanilla HTML/CSS, no frameworks. Deployed via GitHub Pages with GitHub Actions.
