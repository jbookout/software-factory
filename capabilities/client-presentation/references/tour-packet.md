# Tour packet standard

A tour packet is the printed (PDF) companion to a client's tour day. Every packet uses the same CARR layout so packets and client sites read as one brand. Start from [`assets/tour-packet/template.html`](../assets/tour-packet/template.html); never design a new packet layout.

## Brand

- Navy `#002F6C` carries headings, numbers and rules. Orange `#F57F29` is an accent only: the eyebrow line, the header rule, table header rules, appointment times and the "Tour starts" flag. Never orange body text or orange backgrounds.
- Oswald for headings and figures, Montserrat for body, both from Google Fonts as on the client site.
- White pages. The CARR logo (`assets/site/carr-logo.png`) sits top left on every page. The client's approved logo sits top right, the same file the client site uses, saved as `client-logo.png` beside the packet. Omit it when none is approved; never make one. Copy `carr-logo.png` beside the packet too when building outside this folder.
- Footer on every page: `<Client practice> · Property Tour` and the page number.

## Pages

1. **Tour Day at a Glance**: orange eyebrow `PROPERTY TOUR · <AREA>`, the title, `Prepared for <client> | <weekday, date>`, numbered stops with times beside a tour map, then a **Side by Side** table: Stop, Address, Price, Size, $ / SF, Built, Parking.
2. **One page per stop**: numbered address heading with city, ZIP and use; the appointment time at the right; the property photo beside a stop map; a stat row of five figures, or six when the property has existing income; a short factual description; `Directions in Google Maps ↗` (query is the full street, city, state and ZIP); a ruled **My Notes** area.
3. **Supporting pages** follow their stop when supplied: a floor plan or site plan with the offered space marked.

## Content

- Facts and data only: itinerary, address, price, size, land, year built, zoning, current use, existing income, photos, plans. No questions to ask, recommendations, pros and cons or commentary. The partners bring the expertise in person.
- No contact names, phone numbers or emails of listing agents, landlords or tenants.
- A fact not established reads "Unverified", never a guess or a to-do (see [copy and evidence](presentation-standard.md#copy-and-evidence)). Attribute a listing's own claims to the listing.
- Derived figures are computed from stated numbers. Price / SF is the price over the building size, rounded to whole dollars.
- A property with existing lease income shows the monthly income and the income per leased SF per year (annual income over the leased SF, to the cent) in the stat row (class `stats six`) and the description. The description names the leased SF and its source. Use the leased SF the source states. Derive it as the building less the space available only when the source says that space is vacant now and the rest of the building is leased. Otherwise the rate reads "Unverified".

## Maps and images

- Maps come from the public-domain U.S. Census TIGERweb Transportation export (`tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Transportation/MapServer/export`, `bboxSR=4326&imageSR=4326`), lightened in CSS, with numbered navy pins placed from the property coordinates and the credit `U.S. Census Bureau TIGER/Line`.
- Use the client site's approved property photos. Crop off any badge or number baked into an image. Credit third-party imagery such as street view.

## Render and check

Render letter size with headless Chrome (`--print-to-pdf --no-pdf-header-footer`), then read every page image before delivery: logos, numbering, no overflow, no stray badges, footer page numbers.
