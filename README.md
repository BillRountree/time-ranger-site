# Time Ranger promo site

One-page static site (HTML, CSS, a little JS). No build step: open `index.html` or serve the folder.

```
python -m http.server 8080
```

## Gameplay loops and stills

Feature and level media live in `assets/media/`. A gameplay loop is three files with the same name: `.webm`
(VP9, tried first), `.mp4` (H.264 fallback) and `.jpg` (poster, also shown when reduced motion is on). The
markup is `<video class="loop" autoplay muted loop playsinline preload="metadata" poster="...">` with both
sources; `main.js` plays each loop only while it is on screen. A slot that is still a plain `<img>` takes a
`.jpg`. Remove a slot's `<span class="tag">` once it has real media.

| Slot | Media |
|---|---|
| Dual-wield gunplay | loop `feature-dual-wield` (Trading Post explodes) |
| Dodge & ricochet | loop `feature-dodge` (bullets shot back on the bank floor) |
| Time is currency | loop `feature-time` (+1.0s per kill, graveyard) |
| Boss showdowns | loop `feature-boss` (bank mech) |
| Paradox encounters | loop `feature-paradox` (Viking longship out of a rift) |
| Challenges & leaderboards | still `feature-challenges.jpg` |
| Stage 01 Wild West | still `level-01.jpg` |
| Stage 02 Bank Heist | still `level-02.jpg` |
| Stage 03 Coming soon | still `level-03.jpg` |

Loops are cut from in-game recordings (LightGunVR `tools/highlights`) and stills come from the Editor photo
mode `SiteShots` in LightGunVR (`Assets/Core_Project/Editor/Trailer/SiteShots.cs`), which plays a level on
its real rail and poses both pistols like a player's hands. Screenshots are in `assets/img/shots/`, key art
and logos in `assets/img/`. The logo is `logo-2026.webp` / `logo-2026-sm.webp`, trimmed from the game's menu
logo; `favicon.png` and `apple-touch-icon.png` come from the same art.

## Links to keep up to date

- Launch is Meta Quest only: wishlist and demo links are in the hero, the "Where to play" section and the final CTA.
- SteamVR / PC VR: marked "Coming soon" in "Where to play"; swap the disabled button for a link when the page is live.
- Trailer: YouTube id `glyHTb7BkSE` on the `.yt` button (the player loads only when clicked).
- `privacy.html` and `terms.html` hold the Time Ranger privacy policy and terms (privacy policy updated 14 December 2026), styled by `legal.css`. The footer links to both and to invisiblegamedesign.com.
- Deploy: GitHub Pages is switched off on purpose. The site does not go live until Bill says so; work on draft
  branches, not `main`.
