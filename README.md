# NourishMe — Vegetarian Meal Planner

A free, browser-based vegetarian meal planner for athletes who weight train on a plant-based diet.

## Live site

[www.nourishme.info](https://www.nourishme.info)

## What it does

- Enter your height, weight, age, sex, and training goal
- Add ingredients you already have at home
- Get 3 real vegetarian recipes matched to your ingredients (live from TheMealDB)
- See your personal daily macro targets (calories, protein, carbs, fat) calculated using the Mifflin-St Jeor formula
- Automatically filters out every recipe containing meat or seafood
- Generates a grocery list for ingredients you still need to buy
- Smart Grocery Optimizer suggests a balanced $25 budget shop
- Swap any meal instantly without regenerating the full plan
- Print or save your plan as a PDF

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Fonts | Google Fonts (Inter + Sora) |
| Recipe data | [TheMealDB](https://www.themealdb.com) free API |
| Macro formula | Mifflin-St Jeor BMR × 1.725 activity factor |
| Ads | Google AdSense (placeholder — add your Publisher ID) |
| Hosting | Hostinger shared hosting |

## Files

```
nourishme/
├── index.html       ← Main app
├── about.html       ← About page
├── contact.html     ← Contact page
├── privacy.html     ← Privacy policy (AdSense required)
├── sitemap.xml      ← For Google Search Console
├── robots.txt       ← Crawler instructions
└── README.md        ← This file
```

## Deploying to Hostinger

1. Log in to Hostinger hPanel
2. Open **File Manager** → navigate to `public_html`
3. Upload all files from this repository directly into `public_html`
4. Your site will be live at your domain immediately

## Before applying for Google AdSense

1. Replace every instance of `ca-pub-XXXXXXXXXXXXXXXX` with your real Publisher ID
2. Replace `data-ad-slot="XXXXXXXXXX"` and `data-ad-slot="YYYYYYYYYY"` with your real ad unit slot IDs
3. Set up a real email at `hello@nourishme.info` via Hostinger Email
4. Submit `https://www.nourishme.info/sitemap.xml` to Google Search Console

## Local development

No build step needed. Just open `index.html` in any browser:

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/nourishme.git
cd nourishme

# Open directly in browser (Mac)
open index.html

# Open directly in browser (Windows)
start index.html
```

## License

© 2026 NourishMe.info — All rights reserved.
# Nourishme
