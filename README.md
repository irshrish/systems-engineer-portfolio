# IT Infrastructure Engineer Portfolio — Mohamed Ersath

A single-page portfolio site: one self-contained HTML file, no build step, no framework.

**Live view:** https://irshrish.github.io/systems-engineer-portfolio/

## What's in here

| file | what it is |
|---|---|
| `index.html` | the site. Styles, content and all 26 project screenshots are inline as base64, so it opens straight from disk. |
| `Mohamed-Ersath-Portfolio.html` | the same page under a name-friendly filename, for sharing or printing. |

Open either file in a browser — no server needed.

## Contents

About, career timeline, 31 project cards (parking kiosk suite, Windows cutting-planner apps, six workplace systems — performance appraisals, material-request tracking, inventory & accounts, non-inventory stockroom control, local purchase and an Outlook add-in — Android apps, a PC assistant, seven systems & desktop tools, fourteen phone builds), capability list, and contact link. The dashboard image on the parking card and the board on the material-request tracker are **demo views built on sample data** — they are not connected to any live system, and the numbers in them are illustrative. Every other screenshot is a real capture of the app running; where a capture showed something that should not be public, that region is pixelated in place and the card keeps its real layout. The server-hosted workplace systems are described as installed and running on our office server PC; no addresses, ports or machine names are published.

## Tech

Hand-written HTML + CSS with a small amount of vanilla JavaScript for the scroll reveals and the click-to-enlarge screenshot viewer. Design tokens are kept in one block at the top of the file, so the whole colour scheme can be restyled in one place.

## Deploying

GitHub Pages serves `index.html` from the repository root on the `main` branch. Any static host works the same way — the file has no external dependencies.
