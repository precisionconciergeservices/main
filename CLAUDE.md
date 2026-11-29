# Precision Concierge website

Live site: https://precisionconciergeservice.com (GitHub Pages, branch `main`, folder `/`).
Pushing to `main` publishes the site in about a minute. There is no build step.

## Editing
- Plain HTML/CSS/JS. Edit the `.html` files directly. The header and footer are repeated on every page, so change all 7 pages (index, about, services, service-areas, faq, contact, privacy) when editing them.
- Styles: `css/styles.css`. Scripts: `js/main.js` (menu, FAQ, quote form).
- Links use clean addresses (`/about`, not `about.html`). Keep it that way.
- After pushing, check the live page loads before saying it's done.

## Business facts (keep consistent everywhere)
- Phone: (561) 713-5710, dial link `tel:+15617135710`
- Email: info@precisionconciergeservice.com
- Service areas: Broward County, Palm Beach County, and the Treasure Coast, in that order. Name only these three regions, never individual cities (contact form hint text is the only exception).
- Services: residential and estate packing; Professional Organization (closets, kitchens, pantries, garages); Art & Antiques (hand-wrapped packing for fine art, antiques, sculpture, mirrors and glass); and Designer Logistics (pickup, delivery, unpack, place and install of individual furniture, art and antique pieces for interior designers and collectors). Unpacking at the new home happens only when the client selects it and does not include organizing; organization is a separate service. Not a household moving company. Corporate relocation and the separate "Destination Unpacking" service were removed Nov 2026; do not bring them back.

## Brand
- Use only the official logo in `images/` (`logo.png`, `logo-mark.png`, `logo-original.png`). Never create a substitute monogram.
- Fonts: Playfair Display (headings), Lato (body), Cinzel (wordmark).

## Do not change without asking
- `CNAME` (custom domain)
- `FORM_ENDPOINT` in `js/main.js` (sends quote requests to the Website Leads Google Sheet, which feeds the hub)
- `hub/` (short link to the operations hub; kept out of search results)
