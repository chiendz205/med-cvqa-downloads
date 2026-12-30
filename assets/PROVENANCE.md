# Asset provenance

- `conversation-empty-light.png`: original screenshot from `docs/source-code/assets/screenshots/conversation-empty-light.png` in this repository. Captured by `frontend/scripts/capture-screens.mjs` at 1440 × 900 using `frontend/scripts/ui-fixture.mjs`. It demonstrates the real application UI with synthetic fixture data; it is not a diagnostic result. Website copy retains that distinction. Pixels are unchanged; origin metadata is embedded in the website copy only.
- `fonts/ibm-plex-sans-{latin,vietnamese}-{400,600}-normal.woff2`: copied from the existing locked `@fontsource/ibm-plex-sans` package in `frontend/node_modules`. IBM Plex Sans is already the product's bundled font. SIL Open Font License 1.1 is included as `fonts/OFL.txt`.
- `favicon.svg`: authored from the application's existing pulse-mark vocabulary using simple vector paths; no external illustration or generated medical imagery.

No third-party requests are needed to display the site. The build copies only the required font subsets and weights.
