# Playbooks by Parker

Parker Harris's personal brand site, live at [playbooksbyparker.com](https://playbooksbyparker.com). Free plays for work and life, currently in coming soon mode.

One page, no build step. Open `index.html` in a browser and it runs.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site: layout, styles and code |
| `parker.jpg` | Photo in the "Hi, I'm Parker" section |
| `face.jpg` | Profile pic on the tweet cards |
| `signature.png` | Signature, shown if the handwriting animation can't run |
| `share.jpg` | Preview image when the link is shared |
| `favicon.png`, `apple-touch-icon.png` | Browser tab and home screen icons |
| `404.html` | Page people see on a broken link |
| `robots.txt`, `sitemap.xml` | For Google and other search engines |
| `CNAME` | Connects the site to playbooksbyparker.com. Don't delete it |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Common changes

All of these are in `index.html`.

- **Add a tweet card:** add a line to the `SAUCE` list. Use `|` to start a new paragraph.
- **Launch a play:** find it in the `PL` list, swap the "what you'll get" list for the real steps, and change `false` to `true` at the end. The card stops saying "Coming soon" by itself.
- **Change the goal calculator choices:** edit the `G` (monthly goals) and `C` (customer price) lists.

## Put it live with GitHub Pages

Settings > Pages > Deploy from a branch > `main` and `/ (root)`. On a free GitHub plan the repo has to be public.
