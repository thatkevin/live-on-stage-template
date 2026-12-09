# Live on Stage — GigKit site template

The site template for **Live on Stage** (a project of The Tin Music and Arts), rendered
live by [GigKit](https://github.com/thatkevin/gigkit). Venue-owned template repo
for GigKit's "pull your template from a GitHub repo" feature (#686).

Edit the files and push — with the GigKit push webhook enabled, changes go live
automatically (GigKit fetches the pushed commit). Otherwise hit **Publish** in
the GigKit admin to pull the latest.

Styling: Tailwind v4, **built** and inlined into `_layouts/default.html`
(#1040) — edit `tailwind.input.css` and/or the HTML, then run `bin/build-css`
to re-inline (needs the `tailwindcss` v4 CLI). Typeface: Space Grotesk.
Jekyll-style `_layouts` + page folders; dynamic content (bands, events, news, …)
is injected by GigKit as `site.data.*`.

Design: record-label-style light/editorial layout (#1203) — fixed sidebar nav,
per-band colour roster, big sentence-case headings. Most homepage/inner-page
copy is editable in place via `{% editable %}` snippets (see `_meta.yml`).
