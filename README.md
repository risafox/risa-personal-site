# risafox.io

Personal portfolio site. Pixel-art night skyline drawn procedurally on a canvas, with dialog-style pages.
Single static file, no build step.

## Run locally

    python3 -m http.server 8000

Then open http://localhost:8000

## Edit content

Content lives in the `EDIT ME` block at the top of the `<script>` in `index.html`
(contact links, hero text, about, project lists).

## Notes

- Pages use hash routes (`#about`, `#projects`, `#project-0`) so it works on any static host.
- Respects `prefers-reduced-motion` (no typing effect, static scene).
- Placeholder scene art is generated in code; replace with hand-drawn layers later.
