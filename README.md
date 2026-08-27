# Techfest — Landing Page

A concept landing page for **Techfest, IIT Bombay** (Asia's largest science and technology festival), built as a single self-contained HTML file. No frameworks, no build step, no 3D assets — just HTML, CSS and vanilla JS.

## Concept

**Theme: Mission control / signal telemetry.**

Techfest is framed as a signal broadcast from IIT Bombay's campus to 2,500+ partner colleges and 1.75L+ attendees. The page borrows the visual language of mission-control dashboards and telemetry readouts — a dark blueprint grid, live countdown, signal-path SVGs, and monospace data labels — rather than a generic dark-mode-with-neon-glow template.

### Palette
| Token | Hex | Use |
|---|---|---|
| `--bg` | `#0A0E14` | Page background |
| `--panel` | `#101825` | Card hover / raised surfaces |
| `--line` | `#1E2B3B` | Grid lines, borders, dividers |
| `--amber` | `#FF6A3D` | Primary accent — CTAs, highlights, logo mark |
| `--cyan` | `#57D9E8` | Secondary accent — eyebrows, links, signal lines |
| `--text` | `#EDF2F7` | Primary text |
| `--text-soft` | `#8B98A8` | Secondary / supporting text |

### Typography
- **Space Grotesk** — display headlines, section titles (weight 600–700)
- **Inter** — body copy
- **JetBrains Mono** — labels, eyebrows, stats, countdown, ticker (the "telemetry" voice)

### Signature element
A live countdown to Techfest, rendered as a telemetry readout (`DAYS / HRS / MIN / SEC`) sitting over animated SVG signal paths with pulsing dots — the one memorable, boldest element on the page. Everything else stays quiet and structural around it.

## Structure

1. **Header** — fixed nav, logo mark, register CTA
2. **Hero** — headline, live countdown, signal-path SVG background, scroll cue
3. **Ticker** — scrolling strip of key stats (prize pool, attendees, colleges, edition)
4. **About** — mission brief + 4-stat grid (years running, attendees, colleges, prize pool)
5. **Events** — 6-card "signal channels" grid (Robotics, Hackathons, Case Comps, AI/ML, Workshops, Speaker Sessions)
6. **Speakers** — horizontal scroll strip of confirmed/placeholder speakers
7. **CTA band** — register + become a College Ambassador
8. **Footer** — sitemap links + social

## How to use

Just open `techfest-landing.html` in any modern browser — no server or build step required.

### Things to customize before shipping
- **Countdown date** — set near the bottom of the file:
  ```js
  var target = new Date("2026-12-22T09:00:00");
  ```
  Update to the real festival start date/time.
- **Links** — all `<a href="#">` placeholders (Register, Sponsorship, socials, etc.) need real URLs.
- **Speaker names** — replace the `TBA` cards in the Speakers section once the lecture series lineup is confirmed.
- **Stats** — attendee counts, prize pool, and college counts are placeholders pulled from public Techfest figures; confirm current-edition numbers before publishing.

## Notes

- Fully responsive: nav collapses, stat/event grids reflow to 1–2 columns, telemetry readout drops below the hero copy on narrower viewports.
- No 3D assets, no external JS frameworks — only two Google Fonts loaded via `<link>`.
- Respects reduced visual noise: only two accent colors, flat surfaces, no gradients or glow effects.
