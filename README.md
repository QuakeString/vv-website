# Volt & Victor website

Static site (plain HTML, CSS and JavaScript in one `index.html`, no build step) for Volt & Victor,
handcrafted electronics projects and components for students in Murshidabad, West Bengal.
Orders and forms open WhatsApp with the details filled in.

Includes: photo-wall hero, shop, portfolio, Systems section, wiring diagrams (lightbox),
language switch, Light/Dark/System theme, team, FAQ and contact.
The shop reads live items from Supabase (read-only) and falls back to the built-in list if it is unreachable.
There is no admin page.

## Files
- `index.html`: the whole site
- `images/`: project photos, `images/systems/`, `images/wiring/`
- `assets/favicon.svg`
- `supabase/`: database SQL

## Publish on Netlify
Import the repo, leave the build command empty, publish directory `/`.
