# EDDIE WOULD GO. — Big Wave Culture

A surf-editorial website and personal project built around Hawaiian big-wave surfing and a tribute to Eddie Aikau.

## Pages
- `index.html` — main landing page
- `story.html` — from-scratch surfing tribute page with nested lists, external image, YouTube embed, on-page anchors, custom CSS, and an interactive ocean map
- `game.html` — original Big Wave Run endless-runner game (canvas, keyboard and touch controls, local high score)
- `resume.html` — HTML résumé; public contact details intentionally omitted
- `assets/css/site.css` — custom responsive stylesheet
- `assets/js/site.js` — responsive navigation
- `data/wave-observations.csv` — data starter for a Tableau Public workbook

## GitHub Pages
1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. After deployment, the site should be available at:
   https://one888timothy-glitch.github.io/eddie-would-go/

## Tableau Public requirement — publishing step still needed
The CSV in `data/wave-observations.csv` currently contains **illustrative sample values only**, not verified buoy observations. Do not present or analyze these numbers as real measurements. Replace them with actual downloaded PacIOOS or NOAA NDBC observations and record retrieval dates/source URLs before publishing a Tableau workbook. To finish the assignment's *Tableau* requirement:
1. Open Tableau Public and connect to this CSV (download it from the repository).
2. Create a dashboard with wave height by station and peak period by station; add filters for island and station.
3. Publish to your Tableau Public profile.
4. Copy the Share → Embed Code URL and replace the PacIOOS iframe in `story.html` with Tableau's generated embed iframe.

The current page embeds the interactive PacIOOS Voyager ocean map as a useful live ocean-data feature, but it is **not** a Tableau visualization. Do not claim the Tableau rubric item is complete until the published Tableau view is embedded.

## Image and media credits
- Eddie Aikau lifeguard image: Oldschool Surf Lexikon (linked/captioned on the story page).
- Big-wave surfing imagery: Patagonia and ESPN Press Room image URLs used as remote embeds; confirm reuse/attribution terms if redistributing beyond this class project.
- YouTube: CumulusProductions, “The Eddie Aikau Story”.
- Ocean map: Pacific Islands Ocean Observing System (PacIOOS).

## Notes
- The site is designed to be mobile responsive.
- No phone, email, or home address is published on the résumé page.
- The family relationship note is included as requested.
- “Volcom-inspired” refers only to broad surf/skate editorial styling; no Volcom logo, assets, or brand identity is used.
