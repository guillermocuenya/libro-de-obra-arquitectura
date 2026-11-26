# 🏗️ Libro de Obra Digital

> Offline-first PWA that digitizes the **construction site logbook** for architects: quality checklists, daily log with weather, Gantt planning, budgets and progress certificates.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white) ![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white) ![IndexedDB](https://img.shields.io/badge/IndexedDB-4479A1?style=flat-square) ![SheetJS](https://img.shields.io/badge/SheetJS-217346?style=flat-square)

![Libro de Obra Digital](docs/screenshot.png)

## Overview
An interdisciplinary project between the **Architecture** and **Software Development** programs. It turns the paper/Excel logbook used on construction sites into a mobile-first web app that works on site, even without connectivity. The data model was generated from the original Excel workbook (52 checklists, 1,283 inspection items, 16 chapters).

## Key features
| Module | What it does |
|---|---|
| Dashboard | KPIs, planned vs. actual progress curve, weather alerts for concrete pouring, alerts for expired insurance, delays and overdue orders |
| Quality checklists | 52 checklists / 1,283 items; status, date, measured values, notes and photos from the phone camera; global search and filters |
| Planning | Auto-scheduled Gantt by trade with actual progress and delay detection |
| Daily log | Entries with real weather (Open-Meteo API), staff, trades and photos |
| Orders & notes | Numbered service orders and requests with deadlines, status and digital signature |
| Certificates | Monthly progress certificates from checklist data, price adjustment, advance amortization, retention fund, investment curve and PDF |
| Budget | Item-level costing linked to checklists, markup coefficient, cost per m² |
| Export | Full logbook to PDF, Excel (.xlsx via SheetJS) and JSON backup with photos |
| Calculators | Concrete, masonry, flooring, paint, stairs (Blondel), slopes, rebar |

## Architecture
- **Static PWA** (service worker + manifest): installable and fully offline after first load.
- **Local-first data** in **IndexedDB** — no server, no accounts; JSON backup/restore to move between devices.
- Hand-written SVG charts and Gantt, signature capture, camera input.
- Weather integration with the public Open-Meteo API.

## Run locally
```bash
python3 -m http.server 8080   # http://localhost:8080
```
Load the built-in demo project from the home screen to explore all modules.

## Deploy
Static site, no build step: Netlify (config in `netlify.toml`) or GitHub Pages.

📘 Detailed guide (Spanish): [docs/GUIA.md](docs/GUIA.md)

---

## Author

**Guillermo Cuenya** — Senior QA Automation Engineer / SDET · Telecommunications Engineer  
[LinkedIn](https://www.linkedin.com/in/guillermoadriancuenya/) · [GitHub](https://github.com/guillermocuenya) · [Portfolio](https://guillermocuenya.github.io)
