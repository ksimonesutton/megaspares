# Mega Spares — Built for the Drive

Private interactive design prototype. No live inventory, payments, customer-data submissions or delivery integration.

## Run locally
Open dist/index.html in a modern browser or serve dist/ with any static HTTP server.
Pure HTML, CSS and JavaScript; no package installation or build step.

## Figma / implementation handoff

### Frames and flow
- 1440 px desktop and 390 px mobile suggested frames.
- Home → selected category or make/model/year → Shop catalogue → Product detail → Cart → Checkout preview.
- Performance is a prefiltered catalogue view; About is a separate brand storytelling page.
- Use an 8 px spacing system, desktop width max 1280 px, 40 px outer gutters, mobile 16 px gutters.
- Use Auto Layout for navigation, product cards, pricing, filter controls and checkout summary.
- Use variants: primary/secondary/ghost buttons, active/inactive navigation, product available/enquire, empty/populated cart, product quantity stepper, selected/unselected filters, responsive category grids.

### Design tokens
- Surface/Base #0B0D11
- Surface/Panel #11151A
- Surface/Elevated #171B21
- Border #272E36
- Text/Primary #F2F4F6
- Text/Muted #A0A9B4
- Brand/Red #F1323E
- Lighting/Cyan #46DCFF
- Radius/button 5px; radius/card 8–9px
- Heading: bold uppercase Arial Narrow / Roboto Condensed / sans-serif fallback; body: Inter / Arial.
- Use 13 px/800 label text, 16 px body, 17–22 px card headings, 48–102 px responsive display.

### Assets
The existing Mega Spares monochrome logo is reused as logo.png. The campaign hero and part catalogue illustrations were generated using built-in image generation (not product photography of actual Mega Spares stock); the latter was cropped into eight WebP files. Source image prompts:
- Photorealistic widescreen luxury automotive campaign: black modified classic Japanese performance coupe, dark detailing garage, blue LED roof lighting, satin black floor, usable left-side space for white site type, no text/logos.
- Four-by-two premium studio spare parts contact sheet: brake components, ignition plugs/coil, conical air filter, alternator, coilover, battery, oil/filter and LED bulbs; charcoal backdrop, no text/logos.

### Production connections still required
- Verified Mega Spares inventory and photos, actual ZAR prices, stock from IQ Retail or approved source.
- VIN/part number and verified vehicle fitment dataset; demo make/model/year examples must not be relied on.
- Order service, secure payment provider, fulfilment/delivery system, returns policies and contact details.
- Public launch only after approval.
