[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/TheBenMeadows/benjaminmeadows.com/badge)](https://scorecard.dev/viewer/?uri=github.com/TheBenMeadows/benjaminmeadows.com)

# benjaminmeadows.com

Source for [benjaminmeadows.com](https://benjaminmeadows.com), the professional site of Benjamin Meadows: a resume in two formats, the recommendations he has received, and a short page on speaking and side work. His personal site is [thebenmeadows.com](https://thebenmeadows.com).

## Layout

- `content/` holds all of the copy as JSON. `site.json` is the resume, `recommendations.json` is the recommendations, and `speaking.json` is the speaking page.
- `static/` holds the stylesheet, the script, the font, the favicon, the share image, and the Cloudflare Pages `_headers` file.
- `build.mjs` renders `content/` and `static/` into `dist/`.
- `scripts/check-visibility.py` checks the built pages against a private fact base.

## Build

The build needs Node 20 or later and has no dependencies.

```
node build.mjs
```

The build reads no clock. Every date in the output comes from `content/`, so one commit always produces the same bytes. `dist/manifest.json` lists the SHA-256 of every file plus one tree hash, so a copy of the site can be checked against the build that made it.

To look at the result, serve `dist/` from any static server:

```
python3 -m http.server 8000 --directory dist
```

## Deploy

Cloudflare Pages builds this repository with the build command `node build.mjs` and the output directory `dist`.

## Editing the copy

Each item in `content/` has a `facts` list. The ids point into a fact base that is not in this repository, where every fact has a source and a visibility. An id that starts with `linkedin:` means that the text is already on the public LinkedIn profile.

After any change to `content/`, `static/` or `build.mjs`, run the check. It builds the site first:

```
scripts/check-visibility.py
```

The check fails if an item with copy cites no fact or a fact that is not public, or if the built site contains a figure, a four-word run or a name that appears only in non-public facts, a phone number from the fact base, an email address other than the contact address, or an image with EXIF, XMP, IPTC or PNG text in it. It reads every file in `dist/`, links included, and takes the fact base from `~/Projects/career/facts.json` unless `--facts` gives another path. The Cloudflare build cannot see the fact base, so a local pre-push hook runs the check instead:

```
cp scripts/pre-push "$(git rev-parse --git-common-dir)/hooks/pre-push"
```

`content/site.json` has an `updated` date. Change it when the copy changes. The footer, the sitemap, and the structured data all read it.

## How the pages work

- The Resume and Timeline formats are two radio inputs in a fieldset and `:has()`. The timeline filters are checkboxes and `:has()`. Neither needs the script.
- `site.js` does two things. It keeps `#timeline` in the address so that the timeline can be linked, and it runs the search page against `search-index.json`.
- The Content-Security-Policy allows scripts and styles from this origin only. Do not add inline scripts or styles.
- The print stylesheet prints the resume format on its own.

## License

The code is under the MIT license. See `LICENSE`. The copy in `content/` is not: the recommendations belong to the people who wrote them, and the rest is © Benjamin Meadows. Public Sans is under the SIL Open Font License.
