# levmyshkin.github.io

The front page of **https://levmyshkin.github.io/**: tiles that link to the courses — projects published from their own
repositories as sub-folders (for example [Learn Piano](https://github.com/levmyshkin/learn-piano) at `/learn-piano/` and
[Learn Guitar](https://github.com/levmyshkin/learn-guitar) at `/learn-guitar/`) and other sites (Learn Drupal →
https://drupalbook.org/drupal/drupal-book).

Plain HTML and CSS, no build step:

| File | What it is |
|------|------------|
| `index.html` | the front page with the course tiles |
| `privacy.html` | privacy policy (required by Google AdSense) |
| `styles.css` | all styles (dark theme, light theme for light-mode systems) |
| `favicon.svg` | site icon |
| `ads.txt` | Google AdSense publisher ID — must be at the root of the domain, which is this repository |
| `.nojekyll` | tells GitHub Pages to serve the files as they are |

## Add a course tile

In `index.html`, copy one `<a class="tile">…</a>` block inside `<section class="tiles">` and change:

- `href` — the course address: `/learn-guitar/` for a course repository on GitHub Pages, or a full URL for another site;
- `style="--from: …; --to: …"` — the two colours of the tile's gradient;
- the picture in `<div class="tile-art">` (an inline SVG or an emoji);
- the title, text and tags.

The grid places tiles automatically: one per row on phones, up to three on wide screens.

## Preview on your computer

Any static server works, for example:

```sh
npx serve .            # then open http://localhost:3000
```

(Links such as `/learn-piano/` only work on the live site, where the course is published.)

## Publish

GitHub Pages serves this repository at `https://levmyshkin.github.io/` because of its name.

First time — create the repository and push (with the [GitHub CLI](https://cli.github.com/)):

```sh
gh repo create levmyshkin/levmyshkin.github.io --public --source . --push
gh api -X POST repos/levmyshkin/levmyshkin.github.io/pages -f "source[branch]=main" -f "source[path]=/"
```

After that, every push to `main` updates the live page within a minute:

```sh
git add -A
git commit -m "Describe the change"
git push
```

## Google Analytics and AdSense

Every page starts with the Google tag (`GTM-5FK3CZ33`, Google Analytics) and has the AdSense script and the
`google-adsense-account` meta tag for publisher
`ca-pub-1015104863221116`; `ads.txt` lists the same ID. In AdSense, add the site `levmyshkin.github.io`, then choose
where ads appear under **Ads → Auto ads**.

## License

Code: MIT (see `LICENSE`).
