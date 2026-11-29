# Malhar Bapte Street (portfolio, work in progress)

An interactive street portfolio. Scroll to walk past four shops, open a menu board or door to read the case studies, or switch to the plain list view.

- `index.html` is the whole page (one file, no build step). Open it in a browser, or visit `/portfolio/` on the site.
- Project content lives in the `B` array near the bottom of the file. Add or edit a project there and the menu board, drawer and list view all update.
- The Service Design shop front is Malhar's own artwork. The Systems, UI/UX and Brand and Multimedia shop fronts are placeholder facades to be replaced.
- Wonderland RV cards link to the existing case study pages in the parent folder (`../index.html`, `../website.html`, `../brand.html`, `../work.html`).

- `template/` holds the restaurant drawing template (fixed door and menu board, plus an optional skirting band, plus guides). `art/` is where finished shop artwork goes; the page build uses `art/shop-N.svg` instead of the placeholder for that shop.
