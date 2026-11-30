# KA Campus Navigator / 卡尔斯鲁厄高校导航

**Live site:** https://difeih.github.io/ka-nav/

A fast, offline-capable single-page campus navigator for universities in Karlsruhe (**KIT**, **HKA**, **PH Karlsruhe**, **HfM**, **HfG**, **DHBW**). Find buildings, lecture halls, concert halls, and facilities by number or name, and open turn-by-turn navigation in Google Maps or Apple Maps with one tap.

## Supported Universities

- **KIT** — Karlsruhe Institute of Technology (live data from official campusplan + offline snapshot)
- **HKA** — Hochschule Karlsruhe (Moltkestraße 30 buildings A, B, E, F, K, LI, LB, M, N, R, Mensa, Library, AStA)
- **PH** — Pädagogische Hochschule Karlsruhe (Gebäude 1–4, Library, Caphete)
- **HfM** — Hochschule für Musik Karlsruhe (Schloss Gottesaue, Velte-Saal, Genuit-Saal, Wolfgang-Rihm-Forum, Marstall, Kavaliershäuser, etc.)
- **HfG** — Staatliche Hochschule für Gestaltung / ZKM (Lorenzstraße, Kubus, Lichthöfe)
- **DHBW** — Duale Hochschule Baden-Württemberg Karlsruhe (Erzbergerstraße 121, FBD Library)

## Features

- 🔍 **Multi-university fuzzy search** — e.g. `10.81`, `1081`, `hka e`, `hfm velte`, `ph bau 2`, `zkm kubus`
- 🏫 **University & Category filters** — filter by school or type (Buildings / Lecture Halls / Institutes / Facilities)
- 📡 **Live KIT data + Offline fallback** — fetches KIT's live campusplan data on load and falls back to the embedded snapshot when offline
- 🗺️ **One-tap navigation** — Google Maps navigation, Google Maps pin, Apple Maps, KIT campusplan (for KIT), OpenStreetMap, and coordinate copy
- 🌍 **Bilingual** — English (default) / 中文 toggle saved to `localStorage`
- 🌙 **Dark mode** — auto-detects system preference with high-contrast text

## Data Sources

- KIT: [`data_de.js`](https://www.kit.edu/campusplan/public/scripts/data_de.js) / [`data_en.js`](https://www.kit.edu/campusplan/public/scripts/data_en.js)
- HKA, PH, HfM, HfG, DHBW: Verified coordinates from OpenStreetMap
