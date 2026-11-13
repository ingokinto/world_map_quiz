# World Map Quiz

TerraBlack is a browser-based geography quiz built around an interactive world map. Guess countries, territories, capitals, and flags, or switch to a map of the United States and test your knowledge of its states and state capitals.

## Features

- **Five quiz categories:** countries, US states, US state capitals, world capitals, and national flags.
- **Free mode:** enter answers in any order. Correct answers reveal their map areas.
- **Spotlight mode:** identify the randomly highlighted map area. Use hints or skip a target; correct answers build a streak.
- **Country and territory scope:** switch between 197 sovereign states and the expanded territory set (245+ entries).
- **Flexible answers:** country and state names accept supported aliases, including English and German names. US states also accept their two-letter abbreviations. Fuzzy matching tolerates small typos.
- **Map and progress tools:** filter by region, zoom and pan, highlight borders, view a progress checklist, and inspect revealed entries.
- **Flag quiz and album:** identify flags in Spotlight mode, or collect and filter flags in Free mode.
- **Timer and synthesized sound effects**, with controls to restart a round, mute audio, or reveal the remaining answers.

World capitals and US state capitals switch to Spotlight mode automatically when selected.

## Run locally

There is no build step or package installation. The page is in [`world_quiz.html`](./world_quiz.html). Serve the project directory with a local web server:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/world_quiz.html> in a modern browser. An internet connection is required: the page loads its libraries, map data, fonts, and flag images from CDNs.

## How to play

1. Choose a category and play style.
2. Type an answer in the input. In Free mode, exact matches are accepted as you type. In Spotlight mode, name the highlighted target; capital categories ask for the capital instead.
3. Use **Fuzzy: Auto** to allow typo-tolerant matches while typing, or switch to **Fuzzy: Enter** to apply typo tolerance only when you press Enter. Exact matches are still accepted while typing.
4. Use the region filters and map controls to explore. In Spotlight mode, **Hint** and **Skip** are available.
5. Select **Aufgeben** to reveal the remaining answers, or use the restart button to start the current round again.

## Built with

- HTML, CSS, and vanilla JavaScript
- [D3.js](https://d3js.org/) and [TopoJSON Client](https://github.com/topojson/topojson-client)
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- World and US map data from `world-atlas` and `us-atlas`
- Flag images from [FlagCDN](https://flagcdn.com/)
