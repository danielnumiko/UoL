# Careers and employability prototype

A clickable prototype of the proposed Careers and employability section of london.ac.uk: the landing page and six sub-pages, built from the live site's own markup and CSS.

## Open it

Open `prototype/index.html` in a browser, or serve the folder (for example `python3 -m http.server` inside `prototype/`). The shell frames the pages at 1280 × 832 (Desktop) or 375 × 812 (Mobile); switch between them with the tabs or the left and right arrow keys. Pick any page from the dropdown beside the tabs; it follows along as you click through.

Pages link to each other through the sub navigation, the crumb trail and in-page links. Links to other parts of london.ac.uk open the live site in a new tab.

## What is in it

- `prototype/index.html` is the shell with the Desktop and Mobile tabs.
- `prototype/pages/` holds one HTML file per page: index (landing), students, alumni, schools, employers, federation and about.
- `prototype/pages/assets/` holds the live site's CSS and the photos and logo the pages use.

Accordions, Show all, the mobile "In this section" dropdown and the mobile Global Employability Skills "Show all" work. Forms don't submit.

## Deliberate differences from live

- The enquiry form above the contact details is a stand-in; live's contact slice has no form.
- The mobile "In this section" dropdown appears on every page so the sub-pages stay reachable; on live it is only on pages with child pages.
- Rich text slices use the two-column variant (heading left, content right).
