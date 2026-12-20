# Sraksh

Order page for Sraksh: eggless muffins, healthy cookies, cakes and DIY painting kits, made at home in Flat B711.

Customers tap items, pick a date at least 2 days ahead, and press **Send on WhatsApp**. WhatsApp opens with the whole order already typed. Nothing is stored on the site.

## Files
- `index.html` is the page. Plain HTML, CSS and JS, with no build step.
- `menu.json` holds the menu, prices, WhatsApp number and the yellow notice strip. The page reads it each time it loads.

## Changing the menu or prices
1. Open `menu.json` on GitHub (in the website or the GitHub mobile app) and tap the pencil to edit.
2. Change what you need:
   - `price`: a plain number in rupees, or `null` to show "Price: ask".
   - `available`: `false` hides an item, for example when it's sold out.
   - `notice`: the line in the yellow strip, for example the next festival offer.
   - `section`: one of `muffins`, `cookies`, `cakes`, `kits`, `boxes`.
   - `art`: the drawing to show: `muffin`, `cookie`, `cake`, `jar`, `kit` or `box`. `colour` is its colour.
3. Commit to `main`. GitHub Pages updates the site in about a minute.

## Turning on GitHub Pages
Settings → Pages → Source: `main` branch, `/ (root)` → Save.
The site will be at `https://legaleagles.github.io/Sraksh/`.

## Own domain (later)
If the family buys a domain (for example a `.in` name), add a file called `CNAME` with the domain in it. Then point the domain's DNS at GitHub Pages and set it under Settings → Pages → Custom domain.
