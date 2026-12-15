# Wardell handbook

From the Wardell checkout, run `npm ci` and `npm run build` first. Then run `npm ci --prefix site` and `npm start --prefix site`. Visit the printed loopback address. The preview uses Wardell itself and serves only the generated files from `site/dist`.

Use `npm run build --prefix site` for static HTML. The renderer reads trusted repository Markdown. Keep the ordered guide list and text alternatives in `guides.mamba`. Pair each guide ID with a worked visual example in `illustrations.mamba`. Wide and compact layouts share the same labels. Source links point to escaped code listings. The npm package does not include the site or its renderer.

Install the test browser once with `./site/node_modules/.bin/playwright install chromium --only-shell`. Run `npm test --prefix site` to check links, headings, diagrams, selected navigation and desktop and mobile layouts. Set GUIDE_SCREENSHOTS to an existing directory to capture the opening page and selected illustrations at four widths.

Write a short introduction for each guide in `guides.mamba`. The static build includes the search index and compiles `client.mamba` for the browser. Press / or Ctrl/Command + K to find a section, then Escape to close search. Try a duplicate note on the first page. The exercise runs locally and resets on reload.
