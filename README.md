# Avíspate: The Game of Barranquilla's Roots

**English** · [Español](README.es.md)

Interactive web experience about the intercultural roots of Barranquilla, Colombia. Visitors go through a guided journey (welcome, sign-up, context, rules, game and thanks) and play a card game of 40 trivia questions about immigration, gastronomy, music, dances and traditions of the city.

**Live site:** <https://valeriaflorezs.github.io/avispate/>

## Features

- **Step-by-step journey** with a progress bar: welcome, sign-up form, context video, rules, game and closing.
- **Card game:** 40 cards, each with a short verse, a question and four options; animated box opening, card stack and card flip.
- **Mascot videos** for the welcome and the closing.
- Sign-up and feedback through embedded Microsoft Forms.

## Tech stack

React 19 · TypeScript · Vite · Framer Motion · Anime.js · Oxlint · GitHub Actions · GitHub Pages

## Getting started

```bash
npm install
npm run dev      # local development
npm run build    # production build in dist/
```

Every push to `main` builds the site and deploys it to GitHub Pages (`.github/workflows/deploy.yml`).

## Project structure

```
src/
├── App.tsx          # step navigation
├── steps.ts         # step order and labels
├── components/      # one component per step, plus cards, progress bar and mascot video
├── data/cards.ts    # the 40 trivia cards
└── hooks/, lib/     # reveal animation and asset paths
public/assets/video/ # mascot videos
```

## Author

**Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
