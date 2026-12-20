# SKYCRED · Weather

> **Check the sky’s credit score before you step out.**

**Live:** https://skycred-rouge.vercel.app

SKYCRED is a single-page, CRED-styled weather lookup. Type a city — or tap one of ten popular cities — and get the current conditions on a dark “credit card” with a one-line weather mood. Below the card, the full WeatherAPI.com response is available as formatted and raw JSON, each with one-click copy.

No framework, no build step, no backend, no storage. One static `index.html` deployed on Vercel.

---

## What it does

| Area | Behaviour |
| --- | --- |
| **Header** | Cloud emoji on a gold-to-purple tile, wordmark **SKY** + gold **CRED**, a pulsing **LIVE WEATHER** badge, and the tagline with “credit score” in a gold-to-purple gradient. |
| **Search** | Input (`Enter a city name...`, autocomplete off) + **Search** button. The button and the Enter key both run the same search. Input is trimmed; an empty query does nothing. Typing clears any active city chip. |
| **Popular cities** | Mumbai, Delhi, Bengaluru, Hyderabad, Chennai, Kolkata, Pune, Ahmedabad, New York, London. Tapping a chip fills the input, marks the chip active and fetches that city. |
| **Default** | On page load, Mumbai is fetched with the Mumbai chip active. |
| **Weather card** | City, “region, country” (blank parts skipped), local time in the city’s own timezone (`YYYY-MM-DD HH:mm`), API condition icon + text, temperature rounded to a whole °C, “Feels like N°C”, the mood pill, and three stat tiles: Humidity (%), Wind (kph, unrounded), UV Index (raw). |
| **Mood pill** | Emoji + label + one-line advice from the first matching rule below. |
| **JSON explorer** | **Formatted JSON** (2-space indent) and **Raw JSON** (minified) tabs; scrollable boxes capped at 320 px; each with a **Copy** button that reads **Copied!** for 1.2 s. |
| **Footer** | “Powered by WeatherAPI.com · Not a real credit score, just vibes.” |

## Weather mood rules

`getMood(tempC, humidity, windKph)` checks the rules top to bottom and returns the first match. It reads only temperature, humidity and wind — never condition text, rain, UV or day/night. Rules use the **unrounded** `temp_c`; the card rounds only for display.

| # | Rule | Emoji | Label | Advice |
| --- | --- | --- | --- | --- |
| 1 | temp ≥ 36°C | 🔥 | Scorching Mode | Blazing hot — hydrate and stay indoors. |
| 2 | temp ≤ 8°C | 🥶 | Freeze Frame | Bone-chilling cold — bundle up tight. |
| 3 | 20–28°C and humidity < 60% and wind < 15 kph | 😎 | Blissful & Breezy | Textbook perfect weather — go outside. |
| 4 | humidity ≥ 80% | 💦 | Sticky Situation | Heavy, humid air — expect some sweat. |
| 5 | wind ≥ 30 kph | 🌪️ | Wild & Windy | Strong gusts — hold onto your hat. |
| 6 | temp > 28°C | ☀️ | Warm & Sunny | Pleasant warmth, light layers work. |
| 7 | temp < 20°C | 🧥 | Cool & Crisp | A light jacket will serve you well. |
| 8 | anything else (20–28°C, failing rule 3) | 🙂 | Mild Mood | Nothing extreme — a balanced day ahead. |

## API

One kind of request, made straight from the browser:

```
GET https://api.weatherapi.com/v1/current.json?key=<API_KEY>&q=<city>
```

- `q` is the city text, trimmed and URL-encoded (`New York` → `New%20York`).
- `aqi` and `lang` are not sent.
- One call per search or chip tap; nothing is cached.
- The API key is hardcoded in the inline script of `index.html` by design, because this is a client-side-only static page. For your own deployment, get a free key at [weatherapi.com/signup](https://www.weatherapi.com/signup.aspx) and replace `API_KEY` in `index.html`.
- Attribution: “Powered by WeatherAPI.com”.

### States

| State | Trigger | What the user sees |
| --- | --- | --- |
| **Loading** | Any search, chip tap or page load | Card and JSON hide first; gold spinner + “Fetching weather for {city}…”. |
| **Success** | HTTP 2xx with no `error` object | Card animates in, JSON tabs appear, status hidden. |
| **API error** | HTTP error with a JSON `error` object, or `data.error` | Red message with the API’s own text (e.g. “No matching location found.”); spinner hidden; no retry button. |
| **Network error** | `fetch` rejects (offline, CORS, DNS) or the response is not JSON | Red “Network error — could not reach the weather service.” |

---

## Project structure

```
index.html    the whole app — markup, CSS and vanilla JS inline
README.md     this file
.env          local secrets for tooling (gitignored — never committed or deployed)
.gitignore    keeps .env and editor/OS files out of git
```

## Run locally

There is nothing to install or build. Either:

- open `index.html` directly in a browser, or
- serve the folder with any static server, e.g. `npx serve .`

## Deploy

The site is plain static files, so any static host works:

- **Vercel (current deployment):** https://skycred-rouge.vercel.app — deployed as a production static deployment from `index.html`. You can also import the GitHub repo at [vercel.com/new](https://vercel.com/new) (no framework, no build command, no output directory) or run `npx vercel --prod`.
- **GitHub:** https://github.com/MansiKaira/Weather

## Secrets

`.env` holds the GitHub and Vercel tokens used for pushing and deploying, plus the WeatherAPI key:

```
WEATHER_API_KEY=...
GITHUB_TOKEN=...
GITHUB_OWNER=MansiKaira
GITHUB_REPO=Weather
GITHUB_BRANCH=main
VERCEL_TOKEN=...
```

`.env` is listed in `.gitignore` and is **not** part of the repository or the deployment. The WeatherAPI key does appear in `index.html` because the page calls WeatherAPI directly from the browser — that is inherent to a backend-free build, so treat it as public and use your own free key if you fork.

## Known limitations (as specified for v1)

- The mood ignores condition text, rain, UV and day/night. For example, Mumbai at 31.9°C and 34% humidity with “Smoky haze” is labelled “Warm & Sunny” by rule 6.
- The Search button is never disabled during a request, so rapid searches fire parallel calls and whichever response arrives last is shown.
- An empty or whitespace-only search gives no feedback.
- Error states have no retry button — edit the city and search again.
- Out of scope: forecasts, alerts, radar/maps, geolocation, Fahrenheit or unit switching, air quality, accounts, saved cities, notifications and analytics.

## Credits

Weather data by [WeatherAPI.com](https://www.weatherapi.com/).
