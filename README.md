# Bhava Rotation Explorer

A browser-based Vedic D1 Bhava Rotation explorer.

## Features
- Enter birth date, local time and birthplace.
- Geocode birthplace with Open-Meteo.
- Calculate approximate sidereal longitudes using Astronomy Engine and a Lahiri ayanamsa approximation.
- Calculate an approximate ascendant and display whole-sign houses.
- Select any natal house as temporary Lagna and inspect all 12 relative houses.
- Responsive Celestial Noir interface.

## Deploy to GitHub Pages

1. Create a **public** repository named `bhava-rotation-explorer` under `freakersmind`.
2. Upload `index.html` and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for the deployment workflow to finish.

Expected URL:
`https://freakersmind.github.io/bhava-rotation-explorer/`

## Accuracy and limitations

This is an exploratory MVP, not a professional ephemeris implementation:
- Planet positions use Astronomy Engine's geocentric ecliptic coordinates.
- Lahiri ayanamsa is approximated with a linear precession formula.
- Ascendant calculation is approximate; place timezone uses a coordinate timezone lookup with a longitude fallback.
- Outer planets are not included in the Vedic interpretation.
- Whole-sign houses and classical seven-planet sign lordships are used.
- Aspects, combustion, retrogression, Shadbala, yogas, divisional charts and dashas are not yet computed.
- Derived-house descriptions are interpretive prompts, not claims that every phrase is a literal classical sutra.

For serious chart work, verify placements against a trusted Panchanga/Swiss Ephemeris-based Jyotish calculator.
