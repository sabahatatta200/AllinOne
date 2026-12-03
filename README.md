# AllinOne: B2B sourcing workspace (portfolio demo)

AllinOne is a front-end portfolio project: a workspace where a business buyer browses a catalogue of made-up wholesale
products, compares made-up makers, keeps a shortlist, writes sourcing requests and builds a demo bulk order.
It is not a real marketplace. Nothing is sold, no payment is taken and no message leaves the browser.

**Live demo:** https://sabahatatta200.github.io/AllinOne/

## Features
- Catalogue search, category and quick-pick filters, sorting
- Product pages with minimum order quantity (MOQ), tier pricing and a live quantity estimate
- Maker directory and profiles (capacity, lead time, response time)
- Saved shortlist, local message log with each maker
- Sourcing requests with history
- Bulk order basket that respects MOQ, demo checkout ("Demo card ending 4242, no payment is processed") and order history
- Buyer profile, preferences and a "Reset AllinOne demo" button
- Everything is stored in `localStorage`; responsive from phone to desktop

## Demo login
- Email: `buyer@allinone.test`
- Password: `source123`

You can also create a local demo account. Do not use a real password.

## Run locally
No build step or server code. Open `index.html` in a browser, or serve the folder with any static server,
for example `python -m http.server` and open http://localhost:8000/.

## Tech
HTML, CSS and vanilla JavaScript. Product pictures are simple SVG drawings bundled in `images/products/`.

---
Built by Sabahat Atta · [Portfolio](https://sabahatatta200.github.io/Portfolio/)
