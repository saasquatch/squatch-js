---
"@saasquatch/squatch-js": minor
---

Widget iframes now set a `title` attribute so screen readers can identify them. Set it with the `iframe-title` attribute on `<squatch-embed>`/`<squatch-popup>` (or `<impact-embed>`/`<impact-popup>`), or with the `iframeTitle` option when rendering programmatically. If it is missing or blank, the title falls back to the last segment of the widget type (e.g. `w/referrerWidget` becomes "referrerWidget").
