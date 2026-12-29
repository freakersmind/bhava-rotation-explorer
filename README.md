# Bhava Rotation Explorer — V2 enhanced prototype

Replace the files in the root of your existing GitHub repository `freakersmind/bhava-rotation-explorer` with these files. GitHub Pages will redeploy at the same URL: https://freakersmind.github.io/bhava-rotation-explorer/

## Added
- Calendar date picker and 24-hour time picker (Flatpickr; touch-friendly).
- Birthplace autocomplete with selectable Open-Meteo geocoding results.
- D1–D60 divisional chart selector.
- D1/D9 dignity comparison with colour-coded exalted, debilitated, own-sign, retrograde and combustion indicators.
- Clickable graha selector and Parāśari drishti house-target explorer.
- Basic D1 structural overview and Bhavat Bhavam 4th/9th derived-house framework for all twelve houses.
- Fixed dynamic whole-sign house-lord mapping for any ascendant (the previous code referenced a hard-coded `lordHomes` variable that could break the rotated-house detail view).

## Important calculation caveat
This is an expanded educational prototype, not a validated precision Jyotish engine. Planet positions still use Astronomy Engine with an approximate Lahiri ayanāṁśa; the ascendant is calculated with a simplified formula; timezone lookup uses a third-party coordinate service with an approximate fallback. The D2/D3/D4/D7/D9/D10/D12/D16/D20/D24/D27/D30/D40/D45/D60 routines use explicit traditional-style mappings; intermediate vargas without an agreed universal mapping are shown using a simplified harmonic mapping and are labelled as such. Combustion uses broad proximity thresholds. Rahu/Ketu aspects and dignity conventions differ between Jyotish lineages. There is no Shadbala, full avasthā, planetary friendship, exact bhava-cusp system, dasha, yoga scoring or validated D1–D60 ephemeris.

For high-confidence work, the next engineering step is replacing the calculation core with a tested Swiss Ephemeris WASM build and comparing reference charts (including known birth charts) before treating the output as authoritative. The Swiss Ephemeris JS browser package documents browser-side WASM calculations and sidereal modes: https://github.com/swisseph-js/swisseph/blob/main/docs/getting-started.md

## Deployment
1. Download/extract this ZIP.
2. Open your existing GitHub repository `https://github.com/freakersmind/bhava-rotation-explorer`.
3. Upload/replace `index.html`, `README.md`, and `.nojekyll` in the repository root.
4. Commit to `main`; GitHub Pages will publish to the same URL.

## Privacy
No account backend is used. Birth details stay in the browser; birthplace lookup sends the typed location query to Open-Meteo. Flatpickr and Astronomy Engine are loaded from jsDelivr.
