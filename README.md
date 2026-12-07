# Sourov — Personal / Marriage Profile Website

A responsive single-page portfolio made with plain HTML, CSS, and JavaScript. No build tools or package installation are required.

## Run locally

1. Keep `index.html`, `styles.css`, and `script.js` in the same folder.
2. Create/use the `assets` folder next to `index.html`.
3. Put your photos in `assets` using the exact filenames below.
4. Open `index.html` in a browser. For local development, VS Code Live Server is also suitable.

## Image files and recommended dimensions

| Filename | Used for | Aspect ratio | Recommended dimensions |
|---|---|---:|---:|
| `hero-cover.jpg` | Large cover image at the top | 16:9 | 1920 × 1080 px (minimum 1600 × 900) |
| `about-portrait.jpg` | Portrait beside the About Me text | 1:1 | 1000 × 1000 px |
| `gallery-01.jpg` | First gallery image | 1:1 | 1000 × 1000 px |
| `gallery-02.jpg` | Second gallery image | 1:1 | 1000 × 1000 px |
| `gallery-03.jpg` | Third gallery image | 1:1 | 1000 × 1000 px |
| `personal-portrait.jpg` | Larger portrait beside Personal Details | 4:5 | 1200 × 1500 px |

Use JPG or WebP. Aim for roughly 200–500 KB per image after compression, while keeping faces clear. The CSS crops images to fit their frames, so choose photos with the subject near the center or right side for the hero image.

## Personal details to verify before publishing

- The screenshot spells the present address as `Sitakinda` and the permanent-area name as `Nabitexile`. These have been kept as shown; confirm the correct spellings.
- Contact details have been transcribed from the supplied portfolio image. Review them carefully before publishing, and remove guardian contact numbers if you do not want them publicly visible.
- Age is written as 29 for a date of birth of 31 December 1996, as of 8 December 2026. Update the displayed age when appropriate, or remove it and keep the date of birth only.

## Editing the text

Open `index.html` in any text editor and search for the text you want to change. The profile text, family details, addresses, and contact links are all directly in the HTML.

## Features

- Responsive layout for desktop, tablet, and mobile
- Mobile navigation menu
- Smooth anchor navigation and reading-progress bar
- Scroll-reveal animations and subtle image hover effects
- Click-to-enlarge gallery lightbox
- Reduced-motion accessibility support

The page uses Google Fonts when an internet connection is available, with local system-font fallbacks.
