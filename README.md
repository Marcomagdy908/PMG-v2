# 🎬 PMG Cinema — Cinematic Tech. Vintage Soul.

**React · Vite · Bootstrap · TMDB**

A cinema discovery frontend that combines movie browsing with an interactive seat selection demo.

<p align="center"><img src="src/assets/popcorning.gif" alt="PMG cinema popcorn animation" width="180"></p>

## 🍿 Feature reel

- Browse now showing, coming soon, Arabic movies, and popular hits.
- Movie posters, overview text, ratings, and genre details from TMDB.
- Interactive seat selection and a ticket price summary.
- Cinema branding, a loading screen, and reusable navigation.

## 🚀 Getting started

Use Node.js 22.12 or later and npm.

```bash
git clone https://github.com/Marcomagdy908/PMG-v2.git
cd PMG-v2
npm install
npm run dev
```

Open the local URL printed by Vite. To create and inspect a production build:

```bash
npm run build
npm run preview
```

## ⚙️ Movie data

Movie pages use Axios to request TMDB data. The current implementation places API configuration directly in the movie page source files. Configure your own TMDB access there when adapting the project; there is no environment-variable integration for it yet.

## 🗂️ Project map

| Path | Purpose |
| --- | --- |
| `src/pages/` | Movie categories, login UI, and booking page |
| `src/components/SeatSelection.jsx` | Seat selection interface |
| `src/components/Layout.jsx` | Shared page layout |
| `src/css/` | Cinema theme and responsive styles |
| `src/assets/` | Logos, social icons, and animations |

## 📝 Demo scope

The login page is a UI demonstration. Booking confirmation displays an alert; it does not process payments or persist reservations on a backend.

## 🧪 Checks

```bash
npm run lint
npm run build
```


---

[Marco Magdy](https://github.com/Marcomagdy908) · [More projects](https://github.com/Marcomagdy908?tab=repositories)
