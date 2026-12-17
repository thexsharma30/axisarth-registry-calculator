# AXISARTH HOMES – Registry Calculator

A responsive, browser-based property registry estimate calculator built from the Java Swing calculation rules supplied.

## Calculation rules retained from supplied Java code

- Square meters = square yards / 0.8361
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
