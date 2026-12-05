# amyataza.github.io

Personal website of Ali Myataza, served by GitHub Pages at https://amyataza.github.io.

It is a single static page with no build step: `index.html` holds the markup, styles and script. The typefaces (Newsreader and Schibsted Grotesk, both under the SIL Open Font License) are self-hosted in `fonts/`.

## Common edits

- **Booking link:** in `index.html`, find `bookingUrl: ""` near the top and paste the booking page address between the quotes. Every booking button switches from LinkedIn to that page.
- **Running figures:** the sentence, totals and chart data are in the `#running` section and in the `data` array in the script at the bottom of `index.html`.
- **Link preview:** `og.png` (1200 × 630) is the image LinkedIn shows when the link is shared. After changing it, refresh the preview with LinkedIn's Post Inspector: https://www.linkedin.com/post-inspector/
- **Projects:** each project is one `<article class="project">` in the `#projects` section. Copy the first one, paste it below it (a comment marks the spot) and edit the text. One project shows as a wide feature; two or three show as side-by-side cards automatically.
