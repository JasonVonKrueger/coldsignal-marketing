# Cold Signal: marketing site

The landing page for **Cold Signal**, a single-player mystery set at an Antarctic research station in winter and played in a phone browser. This repo holds only the marketing page. The game itself is not in it.

The page is plain HTML, CSS and a little JavaScript in one file, with no framework, dependencies or build step.

## Run it locally

Serve the repo root over HTTP. Image paths are root-relative (`/images/...`), so they won't load if you open `index.html` directly from disk.

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The "Play" links point to `/`, so locally they reload this page instead of opening the game.

## What's here

| Path | Contents |
| --- | --- |
| `index.html` | The whole page: markup, styles and script |
| `images/station-night.webp` | Hero background |
| `images/sublevel.webp` | Security camera section background |
| `images/messages.webp`, `day-one.webp`, `work-order.webp`, `surveillance.webp` | Game screenshots (780×1688) |
| `images/mark.webp` | Logo mark in the header |
| `images/share.jpg` | Social sharing image (1200×630) |

Fonts (Orbitron, IBM Plex Sans and IBM Plex Mono) load from Google Fonts.

## Editing

- **Colors and gutter:** CSS variables in `:root`, at the top of the `<style>` block.
- **Layout:** one breakpoint at 820px. Keep changes working at phone width.
- **Motion:** the `prefers-reduced-motion` rules turn off the hero animation and smooth scrolling. Cover any new animation there too.
- **Hero trace:** the script at the end of `index.html` draws the signal line. Its `gaps` array sets the spacing of the eleven pulses to match the game's recordings.
- **Images:** set `width`, `height` and `alt` on each content image, and add `loading="lazy"` below the fold. Replacement screenshots should keep the 780×1688 size.

## Deployment

The page's metadata gives its public URL as `https://coldsignal.nervoussow.com/marketing.html`, and its "Play" links expect the game at `/` on the same domain. If either address changes, update these in `index.html`:

- the `canonical`, `og:url` and `og:image` tags
- the three `href="/"` Play links

The page also references `/images/logo-128.png` and `/images/logo-256.png` (the favicon and Apple touch icon). These are not in this repo, so the host must supply them.
