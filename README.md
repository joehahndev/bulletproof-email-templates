# Bulletproof Email Templates

A production **modular Marketo email template** and a rendered example from it — built
for The University of Chicago's *ForwARD This Week* newsletter, sent weekly to a large
alumni audience.

> Part of my portfolio — see the case study at
> [portfolio.joehahn.dev](https://portfolio.joehahn.dev).

## Files

| File | What it is |
|---|---|
| `newsletter-marketo-template.html` | The Marketo template itself — a module-based system editors assemble without touching code |
| `newsletter-rendered.html` | A real issue rendered from the template, as it landed in inboxes |

## What to look for in the template

- **Editor-proof modularity** — `mktoModule` blocks the email team drags, reorders,
  and removes per issue; every module keeps working in any order
- **Constrained design tokens** — `mktoList` / `mktoBoolean` / `mktoNumber` variables
  (font family, text/link/background colors, sizes, spacer heights) expose *choices,
  not free text*, so editors can restyle within the brand without breaking rendering
- **Bulletproof table layout** — nested tables, MSO conditional comments, and inline
  styles throughout so the design survives Outlook's Word rendering engine, plus
  responsive `@media` overrides for mobile clients
- **Accessibility & fallbacks** — alt text on imagery, styled text fallbacks behind
  images, VML-safe patterns where needed

Hand-coded HTML email is a distinct discipline from web front-end — no flexbox, no
external CSS, a dozen hostile rendering engines — and this template shows the
patterns that make weekly production sending painless for a non-technical team.
