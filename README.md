# Blogger widgets: table of contents + copy-post card

Two small widgets I use on a Blogger blog. Plain HTML, CSS and JavaScript pasted into the theme: no jQuery, no external requests, and both follow the theme's dark/light mode.

- `toc.html` — a collapsible table of contents built from the post's own `h2`/`h3` headings. It sits after the first paragraph, caps its height and closes when you pick a section.
- `copy-post-card.html` — a card at the end of each article that copies the title, a two-line excerpt, the link and the post labels as hashtags, plus the native share sheet on mobile.

Both read the post DOM only, so they work with any template. Each file is self-contained: one `<style>` block and one `<script>` block.

## How they were built

The write-up with the page-weight numbers before and after: https://www.teqniaat.com/2026/12/speed-up-blogger-without-redesign.html

Live on: https://www.teqniaat.com
