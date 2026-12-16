# Miami-Dade foreclosure auction map

Interactive map of scheduled Miami-Dade clerk foreclosure auctions from January 4 through January 19, 2027, read from the public county auction calendar on December 16, 2026.

Live page: https://moic10x.github.io/miami-dade-auction-map/

This is a research map, not a listing service, brokerage, or legal advice. Check the county site before bidding. Sales can still be canceled or postponed.

## Update later

Replace `index.html` with a new single-file map, then commit and push to the `main` branch of this repo. GitHub Pages will republish the site at the same URL, usually within a minute or two.

```bash
cp /path/to/miami-dade-foreclosure-auctions.html index.html
git add index.html
git commit -m "Update auction map"
git push origin main
```

The page is a single self-contained HTML file. Leaflet and street tiles load from the public internet.
