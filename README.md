# Dr. Sandra & Jithu — Wedding & Betrothal Invitation

Static site (HTML / CSS / vanilla JS) — no build step, no dependencies. Upload the folder to Vercel, Netlify or GitHub Pages, or preview locally with `python3 -m http.server`.

**Groom-side invitation.** Hosts: Mr. Biju George & Mrs. Beena Biju. Bride (Dr. Sandra Joemol Koshy) is always named first.

| | Ceremony | Venue |
|---|---|---|
| **Betrothal** | Thursday, 21 January 2027 · 11:30 AM IST | St. Mary's Kadheeshtha Orthodox Church Auditorium, Thumpamon North, Pathanamthitta District, Kerala |
| **Holy Matrimony** | Monday, 25 January 2027 · 11:00 AM IST | Mar Beselios Gregorios Orthodox Valiyapally, Kalayapuram — officiated (God willing) by H.G. Dr. Geevarghese Mar Theophilos Metropolitan, Ahmedabad & Bombay Diocese |
| **Reception** | Following the Holy Matrimony (no separate time) | Church Auditorium, Mar Beselios Gregorios Orthodox Valiyapally, Kalayapuram |

Best compliments: Jeena B. George.

## Sections (in order)
1. Cinematic envelope opening — `assets/video/envelope-open.mp4` plays; all wording (title, names, dates) is live HTML/CSS laid over it, nothing is baked into the video. Open Invitation / Skip Intro buttons; the final frame is held for `CONFIG.cardHold` seconds. A CSS envelope is used automatically if the video can't play. Seen once per tab.
2. Betrothal invitation card (with the Mark 10:9 verse)
3. Save the Dates + live IST countdown (betrothal first, switches to the wedding automatically) + separate Add to Calendar buttons
4. The Betrothal Ceremony · 5. Wedding invitation card · 6. The Holy Matrimony (officiant on a small card beneath the frame) · 7. Wedding reception
8. Best compliments & closing · 9. Share Invitation / Back to Top

## Before you publish
- **Domain** — the placeholder `https://jithu-sandra.vercel.app` appears in `index.html` `<head>` in four places: `canonical`, `og:url`, `og:image`, `twitter:image`. Replace it with the real address. (The Share button always uses the address the guest is actually on, so it works regardless.)
- **Exact map pins** — the *Get Directions* buttons use Google Maps search links. For exact pins, paste the links into `CONFIG.maps` in `script.js` (`betrothal`, `wedding`, `reception`).
- **Music** — see below. The bundled track is an original placeholder; replace it with a track you are licensed to use.
- **WhatsApp preview** — `assets/share-sandra-jithu-2027.jpg` (1200 × 630, the supplied artwork). If you ever change it, save under a *new* file name and update both image tags (apps cache previews by URL). Re-share the link after deploying.

## Background music
`assets/audio/background-music.mp3` is a short, original, royalty-free instrumental loop generated for this project (the previous project's commercial song was **not** carried over because its use couldn't be verified as authorised). To use your own licensed track, replace the file (keep the name) or change the `src` of `<audio id="music">` in `index.html`.
Behaviour: starts with a smooth fade-in when the guest taps **Open Invitation** or **Skip Intro**; loops; pauses while the browser tab is in the background and resumes on return; a floating round button (bottom-right) toggles it, and the guest's choice is remembered for the tab. If the audio file is missing, the button hides itself. Settings: `CONFIG.music` (`enabled`, `volume`, `fadeMs`).

## Opening video
Reused from the reference project, with the wax-seal monogram repainted from the previous couple's initials to **J & S** (frame by frame), re-encoded at 720×1280 H.264 (~1.3 MB, no audio track) with a matching `poster.jpg`.

## Design notes
- Palette: burgundy `#2a0a0e / #5A1A22`, ivory `#FAF6EE / #EFE6D8`, gold `#B89B6A`. Pinyon Script (names), Cormorant Garamond (formal text), Jost (small caps labels) — **self-hosted** in `assets/fonts/` (no Google Fonts request).
- Text inside the framed ceremony cards is sized to the frame; `script.js` shrinks it slightly (`--fit`) if it would ever overflow on a small screen.
- Free momentum scrolling (no scroll-snap); smooth scrolling for in-page links. No horizontal overflow checked at 320, 375, 390, 430 px and 1280 px wide.
- The wax-seal monogram on the cards is live text in `index.html` (`.seal__mono`) — search for `S&amp;J`.

## Editing dates / details
Times and calendar text live in `CONFIG` at the top of `script.js` (countdown targets, `.ics` events). Visible wording is in `index.html`.
