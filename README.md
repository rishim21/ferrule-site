# Ferrule website

The marketing site for [ferrule.ai](https://ferrule.ai) and the clickable product demo.

| File | What it is | Live at |
| --- | --- | --- |
| `index.html` | Marketing website | https://ferrule.ai |
| `demo/index.html` | Product demo with sample data (fictional distributor) | https://ferrule.ai/demo/ |
| `netlify.toml` | Tells Netlify there is no build step and to publish this folder as is | |

## How updates go live

Netlify watches the `main` branch. Every change merged into `main` is published to ferrule.ai within a minute or two. No build tools are needed: each page is a single self-contained HTML file.

## Notes

- The demo uses made-up sample data (Bramble & Pike Bearing & Power). Part numbers and prices are illustrative.
- The "Book a time" button shows an email fallback until a booking link (Calendly or Cal.com) is added.
 
