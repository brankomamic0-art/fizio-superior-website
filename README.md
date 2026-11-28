# fizio-superior.hr — Clinic Website with AI Assistant

Website, AI assistant and technical SEO for **Fizio Superior**, a physiotherapy and neurorehabilitation clinic in Split, Croatia.
Built and maintained as a freelance project. The site content is in Croatian.

**Live:** https://fizio-superior.hr

## Features

- **AI assistant (OpenAI API)**: answers visitor questions using only the clinic's own website content.
  - Refuses off-topic questions (e.g. general knowledge) and keeps answers on the clinic's services
  - Links visitors to the relevant pages on the site (services, neurorehabilitation, contact)
- **Technical SEO**
  - JSON-LD structured data for the clinic (local business, services)
  - Google Search Console setup, sitemap and indexing
  - NAP consistency and local citation 
  - `llms.txt` for AI search engines
- **Blog** with an admin area for publishing posts
- **Contact form** with email delivery via Resend platform
- **Performance**: images converted to WebP with helper scripts

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Node.js (`server.js`) |
| Frontend | HTML, CSS, JavaScript |
| AI | OpenAI API (`chatbot.js`) |
| Email | Resend |
| Deployment | Docker, Railway |
| Scripts | Python and Node.js (image conversion, reference updates) |
| Development | AI-assisted (Claude Opus 5.5, Claude Design) |

The website was built using AI-assisted development. SEO strategy and implementation were done independently.

## Project structure

```
server.js        # web server and API endpoints (chatbot, contact form)
chatbot.js/.css  # AI assistant widget
usluge/          # services pages
neurorehabilitacija/
blog/, admin/    # blog and admin area
scripts/         # helper scripts
```

## Running locally

```bash
npm install
# create a .env file with your own keys:
# OPENAI_API_KEY=...
# RESEND_API_KEY=...
node server.js
```

## Status

Website delivered in May 2026. SEO work is ongoing.

---

*Web stranica fizioterapijskog centra Fizio Superior, Split. Izrada: Branko Mamić*
