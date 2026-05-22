# Nine On Nexus Media

A clean, responsive static website for Nine On Nexus Media — a Pretoria-based photography and media studio. The site showcases services, portfolio highlights and includes a contact form backed by a serverless function.

## Quick Start

- Open the site locally: simply open [index.html](index.html) in your browser.
- For local serverless development (optional):
  1. Install Vercel CLI: `npm install -g vercel` or `pnpm install -g vercel`
  2. Create `.env.local` with your Zapier webhook URL:
     ```
     ZAPIER_WEBHOOK_URL=https://hooks.zapier.com/hooks/catch/YOUR_WEBHOOK_ID
     ```
  3. Run `vercel dev` to run functions locally.

## Project Overview

- Frontend: HTML5, CSS3, vanilla JavaScript
- Serverless: Vercel function at `api/contact.js` handles form submissions
- Fonts & Icons: Google Fonts and FontAwesome

## Project Structure

```
NineOnNexus/
├── index.html
├── about.html
├── visual-media.html
├── portfolio.html
├── contact.html
├── style.css
├── main.js
├── api/
│   └── contact.js
├── Assets/
└── README.md
```

## Deployment (Vercel)

1. Install Vercel CLI:
```bash
npm install -g vercel
# or
pnpm install -g vercel
```
2. Deploy:
```bash
vercel
```
3. Add `ZAPIER_WEBHOOK_URL` in Project Settings → Environment Variables for production.

## Customization

- Edit `style.css` to change site styles
- Update HTML files to change content or images
- Modify `main.js` for interaction behavior

## Contributing

1. Fork the repo
2. Create a feature branch
3. Make changes and test locally
4. Open a pull request

## Contact

- Email: nineonnexusmedia@gmail.com
- Phone: +27 81-404-5420

---
Updated README: improved Quick Start, clearer structure, and deployment notes.