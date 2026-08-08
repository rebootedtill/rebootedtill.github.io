# rebootedtill.github.io

This is the source for my personal site — a small corner of the internet that's just mine. One hand-written HTML page: no framework, no build step, no tracking, no dependencies. Just a file that loads fast and says hello.

The design takes cues from sites I admire — [ja.mt](https://ja.mt), Arc, and Dia: warm paper tones, an editorial serif, lots of breathing room, and a bit of personality. It covers what I'm making, what I'm reading and watching, the software I can't live without, and a few things that are true about me.

## What's inside

- **`index.html`** — the entire site. All the CSS and JavaScript live inline in this one file, so it's completely self-contained.
- **`.nojekyll`** — tells GitHub Pages to serve the files as-is instead of running them through Jekyll.

## Running it

Open `index.html` in any browser. That's it — there's nothing to install or compile.

## How it's hosted

Served with [GitHub Pages](https://pages.github.com) straight from this repo. Because the repo is named `rebootedtill.github.io`, it publishes to the root of my user site.

<details>
<summary>Setup steps, for future me</summary>

1. **Settings → Pages**
2. **Source:** Deploy from a branch
3. **Branch:** `main`, folder `/ (root)`, Save
4. Live at `https://rebootedtill.github.io` after ~1 minute.

**Custom domain:** add it under Settings → Pages, then point DNS at GitHub — four `A` records (`185.199.108.153`, `.109`, `.110`, `.111`) for the apex, or a `CNAME` to `rebootedtill.github.io` for `www`. Enable *Enforce HTTPS* once the cert provisions.

</details>

---
*Drafted with Dia*
