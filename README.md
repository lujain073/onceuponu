# Once Upon U ✨

**Your Story. Your Magic.** — Personalized children's storybooks, made in Jordan.
**قصتك. سحرك.** — قصص أطفال مخصصة باسم طفلك، من الأردن.

This repository holds the Once Upon U storefront (front-end prototype), the brand assets and the source storybooks.

## What's inside

| Folder / file | What it is |
|---|---|
| `index.html` | The full bilingual storefront (Arabic RTL / English LTR) in one file |
| `img/` | Optimized WebP images used by the site (logo, book pages, covers) |
| `source/books/` | Original storybook PDFs (Nay — mobile + square print proof, Tino) |
| `source/brand/` | Approved logo, brand board, Nay illustrations |
| `source/pages/` | Page overview sheets and redesigned Tino pages |
| `docs/PROJECT_BRIEF.md` | The full project brief (requirements) |
| `docs/REPLIT_AGENT_PROMPT.md` | Ready-to-paste prompt to build the real backend + admin panel on Replit |

## Features in the prototype

- Homepage with the **Story Portal** (opening-book animation) and **Write their name in the stars** constellation
- Mega menu, book catalog with search, filters and sorting
- Products: **Nay and the Little Star Keeper** (printed 18 JOD / PDF 7 JOD) and **The Little Dinosaur Friend – صديقي الديناصور** (PDF 7 JOD)
- 6-step **Create Your Book** wizard: child details, story, photo + parental consent, format, preview, review
- Gender-aware Arabic/English text preview for the dinosaur book
- Gift wrapping option (+3 JOD, printed books only) with gift card message
- Cart and checkout: Jordan phone validation, city/area, delivery 3 JOD in Amman / 5 JOD outside Amman
- Payment: cash on delivery (printed) and **CliQ** (alias 0797554446)
- **Story Helper** chatbot (rule-based, Arabic & English)
- WhatsApp button, contact page, FAQ, About, privacy page for children's photos

## ⚠️ Prototype limits

This is a front-end prototype. Orders, sign-ups and photos are **not saved or sent** yet, and there is **no admin panel** yet. Product data, prices and settings are constants at the top of the script in `index.html` (`PRODUCTS`, `CATS`, `SETTINGS`, `SHIP`).

The next step is building the backend + admin panel — see `docs/REPLIT_AGENT_PROMPT.md`.

## Run locally

Open `index.html` through any static server, for example:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

It can also be published with **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).

## Contact

📧 lujainahmad073@gmail.com · 📱 / WhatsApp: 0797554446
