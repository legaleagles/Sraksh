# Sraksh

Order page for Sraksh: eggless muffins, healthy cookies, cakes and DIY painting kits, made at home in our community.

Customers tap items, pick a date at least 2 days ahead, and press **Send on WhatsApp**. WhatsApp opens with the whole order already typed. Nothing is stored on the site.

## The look
Controls are things from a bakery and a painting box: an oven dial shows her real cakes, a muffin tin filters the menu,
paint pots colour a teddy, candles count the children for a party, and a ribbon closes the page.

## Files
- `index.html` is the page. Plain HTML, CSS and JS, with no build step.
- `menu.json` holds the menu, prices and the yellow notice strip.
- `robots.txt` asks search engines not to list the site. The page reads it each time it loads.

## Her kitchen
Open `https://legaleagles.github.io/Sraksh/#kitchen`. No password and no GitHub token.
She can add, edit, hide and delete items, set prices, change photos and the yellow strip, and choose which cakes show in the oven.
Changes are saved on her phone only. **Send your menu** makes a link that carries the items and prices, plus a picture for WhatsApp status.
New photos are too big for the link. **Send menu file** gives a `menu.json` with everything in it: commit it here to update the website for everyone.
The WhatsApp number is never taken from a link or a file.

## Changing the menu or prices
1. Open `menu.json` on GitHub (in the website or the GitHub mobile app) and tap the pencil to edit.
2. Change what you need:
   - `price`: a plain number in rupees, or `null` to show "Price: ask".
   - `available`: `false` hides an item, for example when it's sold out.
   - `notice`: the line in the yellow strip, for example the next festival offer.
   - `section`: one of `muffins`, `cookies`, `cakes`, `kits`, `boxes`.
   - `art`: the drawing to show: `muffin`, `cookie`, `cake`, `jar`, `kit` or `box`. `colour` is its colour.
3. Commit to `main`. GitHub Pages updates the site in about a minute.

## Privacy
- Her phone number isn't shown as text anywhere on the page. It's only used inside the WhatsApp button (set in `index.html` as `PHONE`). Anyone who taps the button can still see the number in WhatsApp. Once her WhatsApp username is active, chats started by new people can show the username instead.
- Her flat number is not on the site. Pick-up details are shared in the WhatsApp chat.
- The page and `robots.txt` ask search engines not to index it, so the site is meant to be shared by link and QR code within the community.
- The site stores nothing on a server. A customer's name, flat number and last order are kept only in their own phone's browser.

## Turning on GitHub Pages
Settings → Pages → Source: `main` branch, `/ (root)` → Save.
The site will be at `https://legaleagles.github.io/Sraksh/`.

## Own domain (later)
If the family buys a domain (for example a `.in` name), add a file called `CNAME` with the domain in it. Then point the domain's DNS at GitHub Pages and set it under Settings → Pages → Custom domain.
