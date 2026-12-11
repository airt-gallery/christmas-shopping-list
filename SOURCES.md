# Sources for the Christmas shopping list

Checked on Sat 12 Dec 2026. The app gives no food advice of its own beyond one general shopping tip, credited below. These are the references for how the app works. Nothing was copied: no code, tables, wording, images or logos.

## The shopping tip (general information only)

- NSW Food Authority, "Shopping": "buy non-perishable food first", "leave chilled and frozen food until the end of the shop" and "pack chilled or frozen foods in an insulated cooler bag for the trip home" (opened 12 Dec 2026). The app starts the deli, meat and seafood, dairy and frozen sections at the end of the list for this reason, and says so in its own words. https://www.foodauthority.nsw.gov.au/consumer/food-safety-home/shopping

## The app's data and buttons

- MDN Web Docs, "Array.prototype.filter()": picks out the items that belong to each section. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter
- MDN Web Docs, "Window: localStorage property": data saved in the browser for this page only. https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage
- MDN Web Docs, "Node: textContent property": unlike innerHTML, textContent does not parse its value as HTML. https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent
- W3C, Understanding WCAG 2.2, Success Criterion 2.5.5 "Target Size (Enhanced)": targets of at least 44 by 44 CSS pixels. https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced.html

## Notes

- Section names are general words, not any shop's layout or brand. No shop or brand names are used.
- Items in the video and tests (mangoes, prawns, bread rolls, cherries, cream, ice, napkins, lemonade, salad leaves) are made up for the demo.
- No personal details are collected. Nothing is sent anywhere.
