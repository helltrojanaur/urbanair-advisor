# 🌿 UrbanAir Advisor

A browser-based prototype that estimates an Indian city resident's daily carbon footprint and suggests practical ways to reduce it.

**Live demo:** https://urbanair-advisor.vercel.app

Built for the 1M1B – IBM SkillsBuild AI + Sustainability Virtual Internship (AICTE).

## Features

- Six-question lifestyle assessment (city, commute, distance, AC use, diet, waste)
- Daily CO₂e estimate with a category-wise breakdown chart
- City AQI figure with health advice
- Eco score, badges and carbon equivalents
- Up to four recommendations
- Keyword-based sustainability chat assistant
- Sustainability pledges

## SDG alignment

- **SDG 11:** Sustainable Cities and Communities
- **SDG 13:** Climate Action

## Tech stack

HTML, CSS, vanilla JavaScript, Chart.js 4.4.0 and Google Fonts. Hosted on Vercel. No backend or database.

## Run locally

```bash
git clone https://github.com/blacktrojanaur/urbanair-advisor.git
cd urbanair-advisor
python3 -m http.server 8000
```

Open http://localhost:8000. An internet connection is needed to load Chart.js and the fonts.

## Project structure

```
├── index.html   # Page layout and assessment wizard
├── style.css    # Styling
└── script.js    # Calculations, recommendations, charts and chat
```

## How the estimate works

`Total (kg CO₂e/day) = Commute + Energy + Diet + Waste`

| Part | Calculation |
|---|---|
| Commute | emission factor per km × one-way distance × 2 |
| Energy | 0.82 × AC hours + 1.2 baseline |
| Diet | fixed value per diet type |
| Waste | fixed value per waste habit |

## Current limitations

- Recommendations and chat are rule-based. No AI model or RAG pipeline is connected yet.
- AQI values are static sample figures, not live data, and the categories do not follow the CPCB scale.
- Emission factors are approximate and not validated.
- Testimonials and impact figures on the page are illustrative.
- Answers are not sent to a server or saved.

## Future scope

- Live AQI from an air-quality API
- RAG assistant using IBM Granite on watsonx.ai, called through a backend
- Sourced and cited emission factors
- Safe rendering of chat input and improved keyword matching

## Disclaimer

Estimates are indicative only and are not a certified environmental audit.

## Author

Ambar Bansal ([@blacktrojanaur](https://github.com/blacktrojanaur))
