# AXISARTH HOMES – Registry Calculator

A responsive, browser-based property registry estimate calculator built from the Java Swing calculation rules supplied.

## Run locally

No build tools or dependencies are required. Open `index.html` in a modern browser.

For a local web server, from this folder run:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy online

### Netlify (quickest)
1. Open https://app.netlify.com/drop
2. Drag and drop the `axisarth-registry-calculator` folder (or its ZIP after extracting it).
3. Netlify will publish the static site and provide a public URL.

### Vercel
1. Create a new project and import this folder from a GitHub repository, or deploy it using Vercel CLI.
2. Framework preset: Other.
3. Build command: leave blank.
4. Output directory: `.`

## Calculation rules retained from supplied Java code

- Square meters = square yards / 0.8361
- Parsauli: Normal ₹4,600/sq. m.; Corner ₹5,060/sq. m.
- Salempur: Normal ₹4,000/sq. m.; Corner ₹4,400/sq. m.
- Government value = ceiling(square meters × circle rate)
- Stamp duty = 7% for Male; 6% for Female
- Stamp commission = ₹300
- Registration = 1% of government value
- Other expenses = ₹10,000
- Total registry expenses = stamp duty + commission + registration + other expenses

## Important

This is an estimate based on the provided code, not a confirmation of current statutory charges. Confirm the rates, stamp duty, registration fee, and any concessions or additional fees with the relevant Uttar Pradesh registration authority before using it for customer quotations.


## Area conversion
The calculator converts square yards (gaj) to square meters using: `square meters = square yards × 0.8361`. For example, 50 sq. yd. = 41.805 sq. m. All valuation and expense calculations use this converted area.
