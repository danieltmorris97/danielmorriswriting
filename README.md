# danielmorriswriting.co.uk

My writing portfolio. It's a plain static site (HTML, CSS and a little JavaScript), so there's nothing to install or build.

## What's where

| File | What it is |
| --- | --- |
| `index.html` | The whole homepage: intro, bylines, latest articles, interviews, the archive, about and contact |
| `scripts/update_feed.py` | Fetches my latest Hotspawn and GameRant headlines and article counts |
| `.github/workflows/update-feed.yml` | Runs that script on GitHub every 3 hours |
| `data/feed.json` | The last headlines and counts the script fetched |
| `assets/css/style.css` | All the styling (the live white and cyan colours are near the top under `:root[data-theme="light"]`; the unused dark theme's colours are just above, under `:root`) |
| `assets/js/main.js` | Archive filters, mobile menu, light/dark switch (turned off), scroll animations |
| `assets/img/work/` | Article thumbnails |
| `favicon.ico`, `icon-192.png`, `apple-touch-icon.png` | The cyan "DM" icons shown in browser tabs, bookmarks and on phone home screens. Browsers cache these hard, so bump the `?v=` on their `<link>` tags in `index.html` and `404.html` whenever they're replaced |
| `assets/img/og-image.jpg` | The picture shown when the site is shared on social media (1200×630). Its "3,600+ articles" is part of the picture, so it doesn't update itself; bump the `?v=` on the `og:image` tag in `index.html` whenever it's replaced |
| `esports/`, `hotspawn/`, `cheatcc/`, `destructoid/`, `gamerant/` | Redirects so links to the old Squarespace pages still work |

## Adding an article to the archive

1. Save a thumbnail into `assets/img/work/` (a 640px-wide `.webp` or `.jpg` is ideal).
2. In `index.html`, find `<ul class="work-grid"` and paste this at the top of the list:

```html
<li class="work-card" data-type="news" data-outlet="hotspawn">
  <a class="work-link" href="https://ARTICLE-URL" target="_blank" rel="noopener">
    <div class="work-thumb"><img src="assets/img/work/FILENAME.webp" width="640" height="360" alt="" loading="lazy" decoding="async"></div>
    <div class="work-body">
      <div class="work-meta"><span class="tag">Hotspawn</span><span class="work-type">News</span></div>
      <h3 class="work-title">Article headline<span class="sr-only"> (opens in a new tab)</span></h3>
    </div>
  </a>
</li>
```

`data-type` must be one of: `opinion`, `tournament-coverage`, `most-read`, `news`, `guides-lists`.
`data-outlet` must be one of: `hotspawn`, `gamerant`, `esports-net`, `destructoid`, `cheatcc`.

The filter counts are typed into the filter buttons near `data-filter="type"`, so bump those numbers if you want them exact.

## The "Latest bylines" feed updates itself

Every 3 hours GitHub runs `scripts/update_feed.py`. It pulls my six newest Hotspawn and GameRant stories and refreshes the article counts (the Bylines panels, the headline total and the About text). If anything changed, it commits the update and the live site follows a minute or two later. Those commits come from **github-actions[bot]**.

- It also refreshes The Gaming Doxie's TikTok follower, like and video counts, plus the view count and bar for each "Featured videos" row. To change which videos are featured, edit the rows under `tt-top-list` in `index.html` (each row's `data-tt` is the video ID, and its cover lives in `assets/img/tiktok/<id>.webp`). The "30M+ video views" and "14 videos past 1M views" figures are typed in by hand.
- Don't hand-edit between `<!-- feed:start -->` and `<!-- feed:end -->` in `index.html`; the next run overwrites it.
- The script also stamps the stylesheet and script links with a version tag (`style.css?v=…`) so visitors never get a stale copy after a change. It does this automatically whenever those files change.
- To refresh right now: GitHub → **Actions** → **Update latest articles** → **Run workflow**.
- If a site can't be reached, the feed keeps its last good headlines. If GameRant changes its page layout, the run shows a warning on the Actions tab.
- GitHub pauses scheduled jobs in repositories with no activity for 60 days. The bot's own commits count as activity, so this only matters if I stop publishing for two months; re-enable it from the Actions tab if so.

## Themes

The site is white and cyan. That's the light theme, switched on by `data-theme="light"` on the `<html>` tag in `index.html` and `404.html`.

The original dark, lime theme is still in `style.css` (it's the base `:root` colours), along with a sun/moon switch for the header, but both are turned off, so visitors can't reach dark mode. To offer it again:

1. In `index.html`, near the top of `<head>`, change `window.THEME_SWITCH = false;` to `true`.

That shows the switch, lets visitors flip between the two themes, and remembers their choice. Light stays the default. (The 404 page always uses light.)

Both themes share the same colour names. The accent comes in three strengths so it stays readable on white: `--accent` fills buttons, bars and borders, `--accent-ink` is for accent-coloured text and icons, and `--accent-display` is for the big headline words. In the dark theme all three are the same lime.

## Publishing changes

Edit a file on github.com (pencil icon → **Commit changes**) and the live site updates within a minute or two.

If editing a local copy instead, run `git pull` before starting, because the feed bot commits to the repository several times a day.
