# Director's Console — NMG Forge 3 Prep Kit

A single-page, no-build web app I built to prepare for [NMG Technologies' Forge 3](https://labs.nmgdigital.com/forge-3.html) — a 6-hour creative sprint judged on creative direction, tool mastery, execution, storytelling, and shipping a finished piece.

It's two things at once:
1. **A working prep tool** — a live countdown to the sprint, a tool cheat-sheet for the stack (Higgsfield, Google Flow/Veo, Figma, Adobe, Meta AI tools), a copyable prompt bank, a storyboard planner, an 11-hour production timeline, and a pre-sprint checklist.
2. **A portfolio piece** — evidence of the same creative-direction and shipping instinct the competition is judging, applied to getting ready for it.

## Run it

No build step, no dependencies, and everything — markup, styling, and logic — lives in one file: `forge3-console.html`.

- Open it directly in a browser, or
- Serve it locally:
  ```bash
  python3 -m http.server 8000
  # visit http://localhost:8000/forge3-console.html
  ```
- Or deploy it for free on **GitHub Pages**: push this file to a repo (rename it
  `index.html` if you want it at the root URL), then in *Settings → Pages* set the
  source to the `main` branch root.

## Structure

```
forge3-console.html   — everything: markup, <style>, and <script> in one file
```

(An earlier three-file version — `index.html` / `style.css` / `script.js` — is
available on request if you'd rather keep them separate for editing.)

## Notes

- The storyboard planner and checklist save to the browser's `localStorage`, so your plan persists between visits on the same device/browser.
- The countdown targets the Forge 3 Final Round: **11 July 2026, 09:00 IST**, per the official notice.
- All dates, links, and logistics are pulled from the official Galgotias T&P notice (1 July 2026) — double-check against NMG's site before relying on them, since sprint details are sometimes finalized closer to the date.
