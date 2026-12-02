# stelianmatei.com

Stelian Matei's personal site, served by GitHub Pages from `main` (custom domain in `CNAME`).

Plain HTML and one stylesheet (`styles.css`), with no build step.

- `index.html`: the home page.
- `blog/index.html`: the list of posts, newest first.
- `blog/<slug>/index.html`: one folder per post. Copy the head and header from `blog/index.html` and put the text in an `<article>`.
- `feed.xml`: RSS. Add an `<item>` for each new post.
