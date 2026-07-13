# Vipers Forge — Company Website

A static, multi-page marketing website for Vipers Forge (Software & Technology Solutions).

## Folder structure

```
vipers-forge-website/
├── index.html          Homepage
├── about.html           About / mission / values / locations
├── services.html        Services, tech stack, industries
├── process.html          The Forge Process (methodology)
├── contact.html          Contact form + contact details
├── css/
│   └── style.css        All styles (design tokens at the top)
├── js/
│   └── main.js           Mobile nav toggle, scroll reveal, contact form demo
├── assets/
│   └── images/
│       └── logo.jpeg      Company logo
└── README.md
```

## How to view it

Just open `index.html` in any browser — no build step, no server required.
For local development with live reload, you can optionally run a simple server:

```bash
# Python
python3 -m http.server 8000

# Node
npx serve .
```

Then visit `http://localhost:8000`.

## Design system

Defined as CSS custom properties at the top of `css/style.css`:

- **Ink** `#1B1712` — primary dark (headers, footer, dark sections)
- **Paper** `#F6F3EC` — primary light background
- **Rust** `#B14A2A` — accent (CTAs, highlights, "strike" moments)
- **Steel** `#4A5A6A` — secondary accent (tags, tech details)
- **Fonts** — Fraunces (display/serif), Inter (body), JetBrains Mono (labels/eyebrows)

## Notes

- The contact form (`contact.html`) is a front-end only demo. To make it functional,
  either wire it to a backend endpoint or a service like Formspree, Getform, or Netlify Forms.
- Update contact details, address, and copy directly in the HTML files — there's no CMS.
- All five pages share the same header/footer markup (no templating), so if you change
  navigation or footer content, update it across all `.html` files.
