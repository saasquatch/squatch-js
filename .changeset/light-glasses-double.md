---
"@saasquatch/squatch-js": minor
---

Widget iframes now set a `title` attribute from the top-level `title` in the widget config values, falling back to a name derived from the widget type (e.g. `w/referrerWidget` becomes "referrerWidget"), so screen readers can identify them.
