# Sachin Kumar | Portfolio

Personal portfolio of **Sachin Kumar**, an aspiring software engineer from Delhi Cantt, India, working in C++, Python and data structures and algorithms.

Live site: https://sachinkumarmandal.github.io/

## What's on the page

- **Hero:** name, role, social links and a live countdown to 2027.
- **About:** a short introduction, quick facts and the daily routine as a code block.
- **Skills:** languages, core areas and tools.
- **Playground:** an interactive sorting visualizer (bubble, selection and insertion sort) with a comparison counter.
- **Projects:** code on GitHub, with work in progress marked.
- **FAQ:** short answers about what I am working on and how to reach me.
- **Contact:** email, WhatsApp and social links, plus a QR code and downloadable contact card (.vcf) with all my details.

## Design

A warm ember palette: deep espresso-burgundy backgrounds, cream text and an orange accent. Headings use the Newsreader serif and body text uses Montserrat, both loaded from Google Fonts. The page includes a film-grain overlay, a glass-style navigation pill, scroll-reveal animations and a scroll progress bar. Animations switch off automatically for visitors who prefer reduced motion.

## Tech

- Plain HTML, CSS and JavaScript in a single `index.html` file
- No frameworks, no build step and no dependencies
- Images are embedded in the file, so it works on its own
- Responsive layout for phones, tablets and desktops
- SEO basics: meta description, Open Graph tags and JSON-LD structured data

## Run it locally

Open `index.html` in any modern browser. No install is needed.

## Deploy on GitHub Pages

1. Name the repository `sachinkumarmandal.github.io`.
2. Put `index.html` (and this README) in the root of the repository.
3. In **Settings → Pages**, choose the `main` branch and the root folder.
4. The site goes live at `https://sachinkumarmandal.github.io/`.

## Customize

| What | Where in `index.html` |
| --- | --- |
| Colors | CSS variables at the top of the `<style>` block (`--bg`, `--blue`, `--text` and so on). `--blue` is the orange accent. |
| Countdown date and label | The `TARGET` and `LABEL` lines in the script near the bottom |
| Name, text, projects, FAQ | The HTML inside `<main>` |
| Social and contact links | The buttons in the hero and contact sections, the footer, and the JSON-LD block in `<head>` |
| Sorting algorithms | The `algos` object in the playground script |

### Updating the QR code

The QR code is a vCard with my name, title, location, phone, email and profile links. If any of those change, regenerate the code (for example with the Python `segno` library) and replace the SVG inside the `.qr-code` element. Update the "Download contact card" link too.

## Contact

- Email: sachinmandle591@gmail.com
- GitHub: https://github.com/sachinkumarmandal
- LinkedIn: https://www.linkedin.com/in/sachin-kumar-3a1a85432
- X: https://x.com/nonpublicsachin
- Instagram: https://www.instagram.com/nonpublicsachin/

Learn. Build. Improve. Repeat.
