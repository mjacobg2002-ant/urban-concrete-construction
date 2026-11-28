# Empire Concrete — demo homepage

Demo homepage for **Empire Concrete** (Horry County, SC), built by Kind Supply Digital
from the `urban-concrete-construction` template to show what their new site could look like.

Uses Empire Concrete's own logo, services, about text, service area and the customer review
from their Square site (my-business-107288-106562.square.site). Photos are stock. No phone
number is shown (none was listed), and the quote form sends and stores nothing.

## What's on the page
Hero (background video) · trust strip · intro · 10 services · project gallery ·
before/after slider · repair & restoration · residential vs. commercial · why choose us ·
4-step process · service areas · about · estimate CTA · demo estimate form · footer.

## Demo rules
- **noindex** everywhere: robots meta tag in `index.html`, `robots.txt`, and the
  `X-Robots-Tag` header in `vercel.json`. Keep them.
- Small **"Concept by Kind Supply Digital"** label (bottom-left) and footer note. Keep them.
- **No real contact details.** No phone, email, address or `tel:` / `mailto:` links.
- **Stock photos** (`assets/img/`, `assets/video/`); logo is `assets/img/empire-logo.png`.
- **Form is a placeholder.** Fields have no `name` attributes and the submit handler only
  shows a "this is a demo" message.

## Personalizing for a prospect
Search-and-replace "Concrete Company" with the prospect's name, swap the service-area
list for their real towns, and only add facts (years, licenses, phone) confirmed on their
own website or Google listing.

## Tech
Static HTML + CSS + vanilla JS. No build step and no dependencies. Google Fonts (Archivo + Inter).

```
index.html       # full homepage
css/styles.css   # design system + all sections + responsive
js/main.js       # sticky header, mobile menu, scroll reveals, before/after slider, demo form
assets/          # stock photography, hero video, favicon
```

## Deploy
Vercel: import the repo as a static site (no build command, output = repo root).
Local preview: `python -m http.server` in the repo root, then open http://localhost:8000.
