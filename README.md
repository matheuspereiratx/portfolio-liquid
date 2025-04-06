# portfolio-liquid

Notes while building a Shopify theme section for models and agencies.

## Why this page

Fake agencies reuse models' pictures. Check where yours are being used.

## What I did

A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

## Embed code used

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Run it

1. Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
2. Create a page and pick the `face-check` template.
3. Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## Things I ran into

- Shopify may block third-party scripts on checkout pages; keep this on a normal page.
- Theme app extensions are the long-term route; this is the quick theme-section way.

## Next

- App block version
- Locale strings
- Preset with intro copy

## Related

Hosted face search from FaceOnLive: https://faceonlive.com/face-search-online/. This repo is the roll-your-own approach.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT
