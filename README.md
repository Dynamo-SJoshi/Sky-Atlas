# India Observable Sky Atlas — 2027 Almanac (IST)

[Build](https://www.google.com/search?q=https%3A%2F%2Fpages.github.com%2F)
[HTML5](https://www.google.com/search?q=https%3A%2F%2Fdeveloper.mozilla.org%2Fen-US%2Fdocs%2FWeb%2FHTML)
[D3.js](https://www.google.com/search?q=https%3A%2F%2Fd3js.org%2F)
[](http://astropixels.com/almanac/almanac21/almanac2027ist.html)
[License](https://www.google.com/search?q=LICENSE)
> Built by **ASTRA** — The Astronomy & Astrophysics Club at the **Indian Institute of Information Technology Surat (IIIT Surat)** as a companion tool for the *Perihelion* newsletter.

## Overview

The **India Observable Sky Atlas** is a single-file interactive web app that shows what is visible in the night sky across all 28 Indian states and 8 union territories for every month of 2027.

Instead of shipping a separate static sky chart for each edition of *Perihelion*, this page covers the full year in one place. Readers can pick any month and region to check IST-timed events, moon phases, seasonal sky conditions, dark-sky hubs, and meridian peak altitudes calculated for that state's latitude.

## Features

- **Full 2027 Coverage (IST):** Switch between all 12 months of 2027 using the month dropdown or `←` / `→` steppers.
- **All 36 States & Union Territories:** Select regions directly on the D3 political map, from the grouped State/UT dropdown, or through the searchable index below.
- **Calculated Meridian Altitudes:** Computes peak meridian altitudes and culmination direction (`N`, `S`, or `Zenith`) for seasonal reference stars and deep-sky targets from each region's latitude.
- **Region-Aware Notes:** Adjusts notes for regional context—such as early eastern sunrise timings, winter fog in the northern plains, monsoon cloud patterns, and far-northeast visibility for the 2 August 2027 partial solar eclipse.
- **Shareable Deep Links:** Every month-and-state combination updates the URL hash (`#2027-08/gujarat`), making it easy to link directly to a specific edition from *Perihelion*.
- **Light & Dark Mode:** Defaults to pure white Light mode with a persistent pure black Dark mode toggle, distinct map zone colors, and keyboard-accessible focus rings.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| HTML5 / CSS3 / Vanilla JS | Self-contained single-file app with no build step or backend |
| D3.js (`v7.9.0`) | Mercator map projection and interactive SVG rendering |
| `udit-001/india-maps-data` | Survey of India-aligned GeoJSON boundaries (including separate J&K and Ladakh UTs) |
| Google Fonts | Consistent `Instrument Serif`, `Inter`, and `JetBrains Mono` typography |

## Running & Linking

There is no build step or package install required.

- **Locally:** Open `index.html` (or `astra_perihelion_india_sky_atlas_2027.html`) in any modern browser. An internet connection is only needed to load D3.js and the India GeoJSON boundaries; if offline, the 36-region directory and all calculations still work.
- **GitHub Pages:** Enable GitHub Pages on the repository root and link directly to any month or state using the URL hash:

```text
https://<your-org>.github.io/<repo-name>/#2027-01/gujarat
https://<your-org>.github.io/<repo-name>/#2027-08/maharashtra
```

## Data Sources & Attribution

- **Planetary, Eclipse & Lunar Phase Timings (IST):** Sourced from Fred Espenak's [AstroPixels 2027 Sky Event Almanac (IST)](http://astropixels.com/almanac/almanac21/almanac2027ist.html). Planetary and star conjunction timings follow AstroPixels' geocentric Right Ascension (RA) convention.
- **Meteor Showers & Illumination:** Major shower peaks follow International Meteor Organization (IMO) solar longitudes; Moon illumination percentages and J2000 meridian altitudes are calculated separately.
- **Map Boundaries:** Loaded via jsDelivr from [`udit-001/india-maps-data`](https://github.com/udit-001/india-maps-data).

## Contributing

Corrections to timings, regional dark-sky spots, or updates for future years (2028+) are welcome:

1. Fork the repository.
2. Create a branch (`git checkout -b fix/update-spots`).
3. Commit your changes and push to your fork.
4. Open a Pull Request.

## License

Open-source under the [MIT License](https://www.google.com/search?q=LICENSE).

ASTRA — Astronomy, AstroTech & Astrophysics Club  
Indian Institute of Information Technology Surat  
*Ad Astra*
