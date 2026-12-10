# Proof Page

Turn campaign numbers into a one-page, plain-English report, including what the numbers cannot prove.

Built by [Plain Speaking Communications](https://plainspeakingcomms.com/psc-tools).

## Use it

Open `app.html` in a web browser (`index.html` is the landing page). Fill in the form, click **Make my Proof Page**, then print, save as PDF or copy the text.

No account or API key is needed. There are no AI calls. What you type is saved only in your browser. The page loads its font from Google Fonts.

## Calculations

| Measure | Formula |
|---|---|
| Share of goal | result / target x 100 |
| Change | (result - earlier result) / earlier result x 100 |
| Total cost | direct spend + (staff hours x hourly cost) |
| Cost per result | total cost / result |
| Return on investment | (traceable revenue - total cost) / total cost x 100 |

## Limits

- Goals where a higher number is better only. It does not handle goals such as lowering unsubscribes.
- US dollars only.
- No live analytics connections. You can type numbers or import them from a CSV export (GA4, email or social media). Files are read in the browser.
- Import reads the first table in a file, up to 2 MB, with US-style numbers.
- You set the cutoff for the "small total" note. It starts at 30, and 0 turns it off. It is a rule of thumb, not a statistical test.
