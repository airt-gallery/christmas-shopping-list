# Christmas shopping list

A free, offline Christmas shopping list for your phone. Add what you need, pick its section of the shop, and the list sorts itself into the order you walk the shop. Tick things off as they go in the trolley.

Built by MSTR BLDR on **AiRT Official**, to teach grouping and sorting a list.

## What it does

- **Add an item.** The item (up to 40 characters), an optional amount (like `6`, `1 kg` or `2 bags`) and its section. Add with the button or the Enter key. The same item twice in the same section, in any mix of capitals, is refused. Up to 200 items.
- **Eleven sections:** Fruit and veg, Bakery, Pantry, Snacks and treats, Drinks, Household and party, Other, Deli, Meat and seafood, Dairy and eggs, Frozen. The four chilled and frozen sections carry a Cold tag and start at the end.
- **Sorted by aisle.** The list shows only the sections with items in them, in your shop's order, each with a count like "1 of 3".
- **Your shop's order.** Move any section Up or Down to match the way you walk your shop, or go back to the starting order.
- **Tick it off.** A tick crosses an item off and sinks it to the bottom of its section, so what you still need stays on top. The top shows how many are in the trolley, with a bar, and a note when everything's in.
- **Delete, clear ticked and clear everything** each need two taps, and disarm after 5 seconds.
- **A hot-day shopping tip** from the NSW Food Authority (general information only).
- Saved in this browser only (key `christmas-shopping-list-data`). Works offline. One file, plain HTML, CSS and JavaScript. No libraries, web fonts, pictures, logos, shop names, trackers, accounts or Ai features. Anything you type is shown as plain text.

The items in the video are made up.

## Group and sort (today's skill)

- **Every item carries its section.** The list is saved in the order you added things, never in shop order.
- **Group:** walk your shop's order one section at a time, and pick out the items in that section. Empty sections are skipped.
- **Sort inside a section:** items still to get first, in the order you added them, then the ticked ones.
- **Worked out fresh every time** from your items and your order, so moving a section or ticking an item rearranges the list straight away.

## How it was tested

Checked in headless Chrome with the internet blocked (64 automated checks, all pass). 600 random lists (0 to 40 items, the starting order and shuffled orders): every section, every item's place and every count matched a separate Python sort. A hand-checked list through the form: grouped in shop order, amounts and Cold tags shown, the Enter key, the same item twice refused (any capitals) but allowed in another section, empty items refused, two-tap delete, ticking crosses off and sinks to the bottom, section counts and the trolley line and bar, all done, unticking, moving sections up and down (top Up and bottom Down disabled), the list following the new order, saved after a reload (items, ticks and order), back to the starting order, clear ticked (only ticked items go) and clear everything (saved data removed), and the 5-second disarm. Odd names (like `<img ...>`, `<script>`, quotes, emoji and right-to-left text) shown as plain text, long names cut at 40, odd or broken saved data falling back safely, every visible button and field at least 44 px, no sideways scroll at 320 px, 390 px and 1280 px, no console errors and no network requests.

## How to run

**Use it free:** https://airt-gallery.github.io/christmas-shopping-list/

Or run it locally:

1. Download `index.html`.
2. Open it in any modern browser, on your phone or computer.
3. On a phone, use the browser's "Add to Home Screen" so it opens like an app.

## The ASTARR prompt used

PROBLEM: Every Christmas my shopping list is a mess. I zig-zag up and down the shop, go back for things I missed, and forget what's already in the trolley. I want a list that sorts itself into the order I walk the shop, so I can tick things off as I go.

ASTARR PROMPT

ACT AS: A friendly Australian app builder who does the family's big Christmas shop and explains how apps group and sort a list in plain words.

SPECIFIC TOPIC: A Christmas shopping list by aisle. I add items, each in a section of the shop like fruit and veg, bakery, pantry, drinks or frozen, and the list groups them by section in the order I walk my shop, so I can tick them off in the trolley.

ACTIONS: Let me add an item with an optional amount and pick its section. Show the list grouped by section, in my shop's order, with a count for each section. Let me move a section up or down to match my shop, and put chilled and frozen last to start with. A tick crosses an item off and sinks it to the bottom of its section, and the top shows how many are in the trolley with a simple bar. Refuse the same item twice in the same section. Delete, clear ticked and clear everything each need two taps. Then test it: random lists checked against a separate sort, every tick, the section order, odd names and a reload.

RESULT&RULES: I want one mobile web page with big buttons, saved on this phone only. No connections to the internet or Ai tools, no accounts, and no outside fonts, pictures, logos or shop names. Plain summery colours. Show anything I type as plain text. Food wording general only, with one tip from a named food-safety source. Australian English, family-friendly, no personal details.

ASTARR = Act As, Specific Topic, Actions, Result, Rules.

## Licence

Code and wording: MIT. See [LICENSE](LICENSE).

---
Sponsored by BizWithAi.ai, your Ai solutions partner.
