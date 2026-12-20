# Good Things, Bengaluru

## Preview

Open `index.html` in a browser. `recommendations.js` is the single separate data file containing all venue IDs and recommendation details; `index.html` loads it as a script, which works for both local previews and hosted sites. `recommendations.csv` is also generated for spreadsheet workflows. Its pins are approximate neighbourhood placements; each card links to Google Maps for the venue location.

## Edit the recommendations

Open `Bengaluru-food-recommendations.xlsx` and edit the **Recommendations** tab. Keep the headings in row 4 and use one row per venue. Choose one label from the **Good for** dropdown: Morning Breakfast, Café Hopping, Birthday & Celebrations, Casual Eat-outs, Food Cravings, Dessert Dates, Fancy Dining, or Late-night Food. The website can display any number of rows that follow this schema.

## Automatic Excel updates

The page checks for a CSV feed every 60 seconds. For a real Excel-to-website sync, the workbook must be online and a publishing flow must expose the `Recommendations` table as a raw CSV feed. A normal OneDrive sharing link is not that feed. Once a feed is available:

1. Host the site over HTTPS and make sure the CSV feed permits browser requests from the site's domain (CORS).
2. In `index.html`, set `SHEET_FEED` near the top of the script to the feed URL.
3. Update the workbook; the website will fetch the newest rows on its next poll.

Until that online feed is connected, the site displays the starter recommendations embedded in the page. An Excel workbook saved only on your computer cannot update a hosted website by itself.
