# CovrIQ app icons

These PNGs are exports of `../covriq-mark.svg`, the black-and-white logo used
in the app sidebar. The filename version is the first ten characters of that
SVG's SHA-256 hash.

- `192` and `512`: standard app icons.
- `maskable512`: solid background with the mark inset for Android icon masks.
- `apple180`: iPhone/iPad home-screen icon.
- `favicon32`: PNG fallback for the existing SVG favicon.

When changing the logo, export new PNGs and update the manifest and HTML icon
links together. These icons do not add offline storage or cache private data.
