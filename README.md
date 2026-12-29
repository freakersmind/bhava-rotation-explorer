# Kundali Report Explorer (V5 · Life-reading update)

A static, browser-based Vedic astrology exploration app for GitHub Pages. It extends the original Bhava Rotation Explorer with a rule-based, evidence-visible birth-chart report.

## Included in this release

- Birth date and 24-hour time pickers.
- Birthplace autocomplete via Open-Meteo geocoding.
- D1 chart, whole-sign house mapping and Bhava Rotation Explorer.
- D1–D60 divisional-chart selector.
- D1/D9 planetary dignity comparison (exalted, debilitated, own sign), estimated retrograde and approximate combustion indicators.
- Visual Graha Drishti Explorer with aspect-target houses.
- Bhavat Bhavam panel showing the 4th and 9th from every natal house.
- New Kundali report topics:
  - Overview and chart structure
  - Personality and temperament
  - Career and vocation
  - Wealth and financial patterns
  - Marriage and relationships
  - Health and vitality (symbolic Jyotish screening only; not medical advice)
  - Education, intelligence and children
  - Home, mother and property
  - Spirituality, foreign connections and release
  - Yoga screening: Gajakesari, Budha-Aditya, Guru-Chandala, Kuja/Manglik, Dhana sambandha, Viparita Raja Yoga and Kendra-Trikona Raja Yoga screening
  - Vimshottari Mahadasha timeline and Antardasha sequence for the current Mahadasha
- Evidence shown alongside interpretations: houses, occupants, lords, placements, dignity and aspects used by each section.
- Client-side operation; birth details are not submitted to a personal account or backend. Place text is sent to Open-Meteo for geocoding when the user searches.

## Deploy to GitHub Pages

1. Extract the ZIP.
2. Copy the contents of `bhava-rotation-explorer/` into the root of the existing repository.
3. Replace the existing `index.html`, `README.md` and `.nojekyll`.
4. Commit to the branch configured for GitHub Pages (for the original project, `main`).
5. Wait for Pages to redeploy. The existing repository URL remains the same.

## Important calculation and interpretation limitations

This is a **prototype / first report release**, not a precision-grade Jyotish calculation service and not a clone of AstroSage's calculation backend.

- Planetary positions use Astronomy Engine with a simplified Lahiri ayanamsa approximation. The ascendant and timezone conversion are also approximate. This is not Swiss Ephemeris.
- Birth-time errors and timezone/DST errors can change the ascendant, house placements, divisional charts and dasha dates.
- D1 uses whole-sign houses. No alternate bhava-cusp system is implemented.
- D2, D3, D4, D7, D9, D10, D12, D16, D20, D24, D27, D30, D40, D45 and D60 have explicit mapping routines in the prototype. Many other D1–D60 intermediate charts use simplified harmonic mappings. All vargas should be cross-checked against a trusted Jyotish reference before interpretation.
- Retrograde is estimated from daily longitude motion. Combustion uses broad thresholds.
- Yoga detection is deliberately labelled screening. It does not yet implement every classical condition, cancellation, exact degree rule, functional benefic/malefic nuance or lineage variation.
- Vimshottari Mahadasha and Antardasha dates are derived from the approximate Moon longitude and nominal 365.2425-day years. Pratyantardasha, Yogini Dasha, transit integration and event-level timing are not included.
- Shadbala, Bhava Bala, Ashtakavarga, Ishta/Kashta Phala, full Avastha systems, planetary war, detailed friendship scoring and verified strength calculations are not implemented.
- Health content is traditional symbolic interpretation only. It must never be used to diagnose, treat or delay medical care.
- Astrology is a traditional interpretive system, not scientifically established prediction. The app should be treated as a learning and exploration tool.

## Recommended next engineering milestone

Replace the approximate calculation core with a bundled and validated Swiss Ephemeris WASM implementation, including a clearly selected sidereal mode, exact timezone handling, ascendant/house calculations and reference-chart regression tests. Then validate all vargas, dasha balance and yoga rules against known test charts before expanding prediction depth.


## V4 interface update
- Reworked the Graha Drishti Explorer into a North Indian-style 12-house D1 chart.
- Hovering a graha previews its Parāśari aspect paths; clicking pins the selection and opens expandable aspect-by-aspect interpretation.
- Each aspect panel shows the target house, sign, occupants, house lord, dignity/placement and conditional interpretation.
- Native date/time inputs replace Flatpickr; visible ±5 minute and ±1 hour controls make time adjustment explicit.
- Secondary technical sections are grouped into expandable panels to reduce initial clutter.
- Aspect paths are whole-sign/sign-based, not degree-exact aspect strength. Rahu/Ketu aspect convention is explicitly labelled lineage-dependent.


## V5 life-reading update
- Life-area tabs now lead with a plain-language interpretive reading instead of only listing houses, lords and placements.
- Career, wealth, relationships, health, education, property, personality and spirituality sections include relatable everyday manifestations and practical blind spots.
- Each life-area reading links its narrative back to the relevant house lords, so the user can inspect the astrological basis.
- Graha Drishti aspect cards now include a “How you may recognise it” section translating the aspect into possible everyday experiences for the receiving house.
- Predictions remain conditional interpretations, not guaranteed events. Reliable event timing still requires validated planetary calculations, dasha and transit cross-checks.
