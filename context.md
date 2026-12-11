# Project Context — The Living Portfolio Tree (Mohamed Rayen Said)

> **Architecture:** 100% Pure HTML5, CSS3 & Inline/Vector SVG (**0% JavaScript**)  
> **Type:** Spatial 3D Multi-Page Portfolio with Cross-Document View Transitions  
> **Owner:** Mohamed Rayen Said — Business Computing student at ISIMM (Monastir), Co-Founder of AMR Solutions (Agritech AIoT), Fullstack & AI Systems builder, and IEEE IAS-PES (IA34/PE31) Advisor  
> **Local Dev Server:** Serve over HTTP (e.g., VS Code Live Server at `http://127.0.0.1:5500`) so Cross-Document View Transitions run under same-origin HTTP rules.

---

## 1. Current Workspace File Structure

```text
Projet_Web/
├── index.html                  # Landing page: Hero Intro + 3-Layer Holo Card + Scroll Fly-Through + #tree 3D Portfolio Tree + Contact Popover + Spotify Dock
├── tech.html                   # 01 // Projects & Tech (GitHub Dark terminal workspace)
├── ieee.html                   # 02 // IEEE & Volunteering (IEEE Navy & Gold global network workspace)
├── achievements.html           # 03 // Achievements (Warm Alabaster & Gold editorial gallery + 4 native [popover] dossiers)
├── personal.html               # 04 // Personal & Passions (Rosso Corsa carbon studio + F1 gantry/telemetry + flip cards + vinyl crate)
├── styles/
│   ├── shared.css              # @view-transition + 3D portal transitions, CSS reset, design tokens, card-explode/card-float animations, sticky topbar, Spotify dock
│   ├── landing.css             # Landing #05070A grid & obsidian scrollbar, Hero intro, 3-layer TCG holo card, scroll-driven flying relics, 3D #tree stage
│   └── universes.css           # Scoped html/body theme backgrounds & scrollbars, portal header badges, branch tendril colors, and all 4 universe component styles
├── assets/
│   ├── album covers/           # 6 real .webp album covers for personal.html 3D vinyl crate (Currents, Shams w 9amar, Alfredo 2, Astroworld, Yeezus, TPAB)
│   ├── barcelona logo.webp     # Official FC Barcelona transparent RGBA crest (3000×3000 WebP — used in index.html #tree & personal.html)
│   ├── Club Africain.webp      # Official Club Africain transparent RGBA crest (3000×3000 WebP — used in index.html #tree & personal.html)
│   ├── profile-pic.webp        # Foreground transparent portrait cutout (1752×2336 RGBA WebP, copied from root profile_pic.webp)
│   ├── holo-dev-symbols.svg    # Pure-vector dev symbol mask (</>, {}, =>, >_, [], #, //, ++, !==, ===, ::, λ, ;) for Layer 1 symbol-only holofoil
│   ├── tree-mark.svg           # Site favicon mark
│   ├── art-circuit-study.svg   # Placeholder framed artwork 1 (personal.html)
│   ├── art-mediterranean-dusk.svg # Placeholder framed artwork 2 (personal.html)
│   ├── ieee-photo-leadership.svg  # Placeholder IEEE snapshot 1 (ieee.html)
│   ├── ieee-photo-ieeeday.svg     # Placeholder IEEE snapshot 2 (ieee.html)
│   ├── ieee-photo-workshops.svg   # Placeholder IEEE snapshot 3 (ieee.html)
│   └── ieee-photo-congress.svg    # Placeholder IEEE snapshot 4 (ieee.html)
├── profile_pic.webp            # Original transparent portrait cutout provided by user
├── tree-reference.jpeg         # Visual reference ONLY — NEVER embedded in HTML or CSS
├── context.md                  # This architectural & design reference
└── *.md                        # Historical build specs (prompt.md, redesign_specification.md, living_portfolio_tree_specification.md, phase_3_specification.md, kinetic_architectural_tree_upgrade.md)
```

---

## 2. What Was Worked On (Completed Architecture & Features)

### A. Pure-SVG 3D Living Portfolio Tree (`index.html#tree` + `styles/landing.css`)
- Built entirely from inline SVG and 3 stacked CSS 3D depth planes (`translateZ(-30px)` depth halos, `translateZ(0px)` master structural core SVG, `translateZ(45px)` floating relics & clickable portal nodes) using `tree-reference.jpeg` strictly as a visual design guide.
- **Architectural Tree Rig (`.tree-rig`, `1400×800` aspect ratio):**
  - 45° angular isometric gunmetal & crystal crown spires.
  - 4 distinct bending/forking multi-segment branches: Cyan Tech (top-left), IEEE Blue & Gold (top-right), Warm Metallic Gold Achievements (bottom-left), and Carbon/Rosso Corsa Red Personal (bottom-right).
  - Split gold + carbon/red roots with collar cuffs anchored onto a 3D extruded mechanical gear pedestal with glowing left-gold / right-red circuit traces and a fading perspective floor grid.
  - 22 floating inline-SVG thematic micro-relics (PCB traces, glass terminal, IEEE constellation/kite, laurel leaves/trophy/certificates, F1 helmet, checkered flags, paintbrush, `33`/`44`/`16`, vinyl, FCB & CA crests).
  - Pure-CSS `:has()` hover & `:focus-visible` illumination: hovering or tabbing to any corner node leans `.tree-rig` in 3D toward that branch and illuminates its matching branch, roots, pedestal traces, relics, and quadrant glow.
  - **Responsive Tree Scaling & Outward 3D Nodes:** On medium-to-large screens (`>= 768px`, tablet and desktop), all 4 `.corner-node` cards lock their diamond pins directly onto the SVG branch tips and extend **outward away from the tree** (`[Card]──◆` on the left, `◆──[Card]` on the right) with a subtle 3D outward `rotateY` perspective angle pivoting around the diamond center, while `.tree-rig` scales dynamically so outward cards never clip viewport edges. On phones (`<= 767px`), `.tree-rig` zooms to `width: min(142vw, 560px)` so all 22 SVG relics remain large and unobstructed above a symmetrical 2×2 glowing button deck below the gear pedestal (`top: 101%` / `calc(101% + 66px)`).

### B. Hero Intro, Sticky Scroll Fly-Through & 3-Layer TCG Holographic Profile Card (`index.html` + `styles/landing.css`)
- **Sticky Scroll-Driven Fly-Through:** `240vh` `.hero-scroll-track` (`view-timeline-name: --hero-transition`) holding a `100dvh` `.hero-sticky-stage`. Scrolling zooms out `.hero-grid` while 8 inline-SVG flying tree relics swoop past in 3D space toward `#tree`.
- **Native HTML Contact Popover (`#contact-popover`):** Triggered cleanly via `popovertarget="contact-popover"` with Top-Layer blurred backdrop and native `ESC` / click-outside dismissal, listing GitHub (`github.com/rayen-said`), IEEE Collabratec (`MohamedrayenSaid956843`), AMR Solutions (`www.amrsolutions.tech`), Email, and LinkedIn.
- **3-Layer 3D Profile Card (Zero JS, 5×5 `:has()` 25-Zone Sensor Matrix):**
  - Uses registered `@property` variables (`--shift-x`, `--shift-y`, `--glare-x`, `--glare-y`, `--foil-x`, `--foil-y`, `--sparkle-x`, `--sparkle-y`, `--holo-angle`) for smooth 60fps CSS transitions across 25 pointer zones (`data-r="1..5"`, `data-c="1..5"`) plus a subtle idle shimmer when unhovered.
  - **Layer 1 — Background (`.holo-layer--bg`):** Matte dark obsidian plate (`#060910`) counter-shifting at `-0.5×` parallax. A multi-pass **Pokémon Cosmos × Yu-Gi-Oh! Prismatic Secret-Rare holofoil** (`45°/-45°` sparkling micro-facet lattice, counter-parallax sunpillar light beams, rotating `--holo-angle` tight multi-cycle diffraction spectrum, and winking 4-point starlight sparkles) is **masked strictly to the developer symbols alone** via `assets/holo-dev-symbols.svg` (`</>`, `{ }`, `=>`, `>_`, `[ ]`, `#`, `//`, `++`, `!==`, `===`, `::`, `λ`, `;`). Zero foil glow leaks onto the matte dark card stock around the symbols.
  - **Layer 2 — Middle (`.holo-layer--glass`):** Standalone floating transparent frosted-glass slab (`top: 10%; bottom: 10%; left: 7.5%; right: 7.5%; border-radius: 16px;`) moving independently at `+0.32×` parallax, with directional specular glass bevel borders, neutral white reflection sheen, inner hairline rim, and deep drop-shadow. Uses a 1:1 coordinate-locked local-space frosted refraction pass (`.holo-glass-refraction` with `filter: blur(4.8px)` and `-0.82×` counter-shift so `0.32 - 0.82 = -0.50` locks to Layer 1) to guarantee **100% uniform frosted glass blur across the entire pane at every 3D tilt angle** without Blink/Skia's 3D `backdrop-filter` clipping bug.
  - **Layer 3 — Foreground (`.holo-layer--fg`):** Separated on the front parallax plane (`+1.0×` shift, `z-index: 4`) carrying your transparent cutout photo (`assets/profile-pic.webp`) completely untouched by both glassmorphism and holographic foil. Anchored at the bottom of the photo by an opaque dark 3-row nameplate (`@rayen-said` + pulsing green `Open to Build` indicator, `Mohamed Rayen Said` + `Contact` button, and `Business Computing · AI & Fullstack Builder`) pinned flush to the glass/photo horizontal inset (`left: 7.5%; right: 7.5%;` = exact `85%` card width) across desktop, tablet, landscape, and phone viewports.

### C. Multi-Page Architecture & Zero-JS Cross-Document View Transitions (`styles/shared.css` + all 5 HTML pages)
- Removed the legacy single-page `<input type="radio">` (`#view-tree`, `#view-tech`, etc.) state machine and `<form id="app-view-form">`.
- Converted the 4 tree nodes on `index.html` into standard `<a>` links (`tech.html`, `ieee.html`, `achievements.html`, `personal.html`), and replaced subpage back controls with `<a href="index.html#tree" class="back-to-tree">&larr; Back to Tree</a>` so returning jumps directly to `#tree` without re-scrolling the hero.
- Enabled Cross-Document View Transitions via `@view-transition { navigation: auto; }` at the top of `styles/shared.css` (linked on every page):
  - **3D Portal Root Transition:** `::view-transition-old(root)` (`vt-portal-out`) and `::view-transition-new(root)` (`vt-portal-in`) animate over `0.45s cubic-bezier(0.16, 1, 0.3, 1)` with perspective zoom-and-fade + synced `:only-child` sibling node transitions.
  - **Node-to-Page Portal Morphing:** Matching `view-transition-name` pairs (`portal-tech`, `portal-ieee`, `portal-achievements`, `portal-personal`) morph each clicked tree node on `index.html` into the destination subpage's unique top header badge (`.panel-header > .panel-kicker` / `.panel-header > .ieee-header-emblem`).
  - Scoped `html.page-*` background colors eliminate white canvas flashes during transitions.

### D. Exploding 3D Cards, Persistent Branch Tendrils, Scoped Scrollbars & Spotify Dock (`styles/shared.css` + `styles/universes.css`)
- **Auto-Exploding 3D Cards:** On every subpage load, `.float-card` elements explode out of depth via `@keyframes card-explode` (`translate3d(0, 0, -250px) scale(0.25); opacity: 0;` → resting `translate3d(0, 0, 0) scale(1); opacity: 1;`) with staggered delays (`0.08s`, `0.16s`, `0.24s`, `0.32s`, `0.40s`, `0.48s`) and `backwards` fill mode (releasing cleanly so post-load `:hover` `translateZ(36px) scale(1.02)` works unobstructed), smoothly chaining into continuous `@keyframes card-float` (using `animation-play-state: running, paused;` on hover/focus).
- **Persistent Branch Fragments:** Glowing theme-colored SVG tree tendrils stay anchored behind subpage cards at `translateZ(-40px)`.
- **Scoped Theme Scrollbars:** Applied directly to `html.page-*` / `body.universe-*` (plus `.achieve-popover` on `achievements.html`) with `@supports not selector(::-webkit-scrollbar)` Firefox fallbacks — isolated per page with zero selector conflicts.
- **Persistent Spotify Dock (`<details class="spotify-dock">`):** Pure-HTML mini-vinyl pill opening an upward Spotify playlist drawer across all 5 pages (strictly monochrome on `index.html` when closed/unhovered).

---

## 3. General Website Design System

### Typography
- **Display Headings:** `Space Grotesk` (`--font-display`)
- **Body / UI:** `Plus Jakarta Sans` (`--font-sans`)
- **Technical Metadata / Terminal / Telemetry / Kickers:** `JetBrains Mono` (`--font-mono`)
- **Editorial Serif (`achievements.html`):** `Newsreader` (`--font-serif`)
- All Google Fonts include resilient local system fallbacks in `styles/shared.css`.

### Page-by-Page Visual Themes
| Page | Route | Theme & Surface Palette | Signature Motif & Interactive Pure-CSS Features |
| :--- | :--- | :--- | :--- |
| **Landing** | `index.html` | Matte Obsidian `#05070A` + `40px` subtle grid | 3-layer TCG holofoil profile card (`5×5` `:has()` grid), native Contact `[popover]`, scroll-driven 3D flying relics, 3D Living Portfolio Tree (`#tree`), monochrome Spotify dock |
| **01 // Tech** | `tech.html` | GitHub Dark `#0D1117`, `#161B22` cards, `#58A6FF` / `#38BDF8` accents | Floating language SVGs (`C++`, `Python`, `Go`, `React`, etc.), terminal window cards with blinking `_` cursors, GitHub repo links, GitHub-blue pill scrollbar |
| **02 // IEEE** | `ieee.html` | Deep IEEE Navy `#003354` → `#00629B` + `#F5A623` gold, `24px` dot-matrix | Floating IEEE & society outline SVGs, 3-step subtimeline checkpoints, expandable `<details class="ieee-drawer">` event stories & snapshots, azure-to-gold scrollbar |
| **03 // Achievements** | `achievements.html` | Warm Alabaster `#FAF8F5`, pure `#FFFFFF` plaques, `#D4AF37` gold hairlines, `#18181B` ink | Editorial museum-plaque gallery, subtle gold laurel/diamond watermarks, 4 native HTML `[popover]` inspection dossiers (`#achieve-modal-1`..`4`), champagne-gold scrollbar |
| **04 // Personal** | `personal.html` | Rosso Corsa Crimson `#4A0407` + diagonal carbon-weave texture, dark glass cards, `#FFF200` accents | Hover/focus 5-red-lights FIA F1 start gantry, matted canvas painting frames, local pure-CSS `:has(#livery-redbull:checked)` Ferrari vs. Red Bull telemetry deck, 3D `rotateY(180deg)` driver flip cards (`LH44`, `CL16`, `MV33`), FCB & CA crests, 6-record spinning 3D CSS vinyl crate, red-to-yellow scrollbar |

---

## 4. Strict Website & Engineering Rules

1. **Zero JavaScript (`0%` JS):**
   - Never add `<script>` tags, `.js` files, or inline event handlers (`onclick`, `onmouseover`, etc.) to any HTML file.
   - All interactivity must stay native HTML5 + CSS3: `<a>` navigation, `<details>`/`<summary>`, `[popover]`/`popovertarget`, `:has()`, `@property`, `@view-transition`, and CSS Scroll-Driven Animations (`view-timeline`).
2. **Never Embed `tree-reference.jpeg`:**
   - `tree-reference.jpeg` is strictly a design reference. Never reference it via `<img>`, SVG `<image>`, or CSS `background-image`.
3. **Reduced-Motion Accessibility (`prefers-reduced-motion`):**
   - Every `@view-transition`, `view-transition-name`, `@keyframes`, and active `animation:` declaration across `shared.css`, `landing.css`, and `universes.css` **must** live inside `@media (prefers-reduced-motion: no-preference)`.
   - Static 3D depth anchors (like `.fragment-tendrils { transform: translateZ(-40px); }`) remain safely positioned in `prefers-reduced-motion: reduce` with `0` running animations.
4. **Unique `view-transition-name` per Document:**
   - Each page may only render **one** element per `view-transition-name` (`portal-tech`, `portal-ieee`, `portal-achievements`, `portal-personal`). Subpage portal rules must stay scoped to `.panel-header > .panel-kicker` and `.panel-header > .ieee-header-emblem` so secondary `.panel-kicker` labels (e.g., `Audio Crate // Heavy Rotation` in `personal.html`) never create duplicate transition names and abort the View Transition.
5. **Preserve Local `:has()` Interactivity:**
   - Do not remove `.sr-only` from `shared.css` or `#livery-ferrari` / `#livery-redbull` from `personal.html` and `universes.css` — they power the local F1 Pit-Wall Constructor Livery toggle.
6. **3-Layer Hero Card Isolation Rules:**
   - **Layer 1 (`.holo-layer--bg`):** Holographic foil stays masked strictly to `assets/holo-dev-symbols.svg`; never wash foil across the dark background plate.
   - **Layer 2 (`.holo-layer--glass`):** Keep neutral white glassmorphism only (no rainbow on the glass). Keep the `.holo-glass-refraction` local-space `filter: blur(4.8px)` approach instead of relying on `backdrop-filter` under 3D `rotateX`/`rotateY` transforms (which Blink/Skia clips mid-card).
   - **Layer 3 (`.holo-layer--fg`):** Keep the foreground portrait cutout (`assets/profile-pic.webp`) and bottom nameplate completely free of glass blur and holofoil, and keep `.holo-card-footer` at `pointer-events: auto` so the `Contact` popover trigger stays clickable above `.holo-tilt-grid`.
7. **Card Auto-Explode Fill Mode Rule:**
   - Keep `card-explode` using `backwards` (not `both`/`forwards`) so normal `.float-card:hover { transform: translateZ(36px) scale(1.02); }` is never blocked by an active animation fill after entry, and keep `animation-play-state: running, paused;` on hover so `card-explode` always completes even if the cursor rests over a card on page load.
8. **Scoped Smooth-Scroll Rule (Zero Hero Flash on `index.html#tree`):**
   - Keep `html { scroll-behavior: auto; }` globally in `styles/shared.css` so cross-document `← Back to Tree` links (`href="index.html#tree"`) land synchronously on `#tree` before `pagereveal` (matching browser Back navigation with zero jump to the Hero section or rapid scroll animation).
   - Keep smooth scrolling scoped exclusively to in-page hero cue engagement inside `styles/landing.css`: `@media (prefers-reduced-motion: no-preference) { html.page-landing:has(.hero-scroll-cue:hover, .hero-scroll-cue:focus-visible, .hero-scroll-cue:active) { scroll-behavior: smooth; } }`.

---

## 5. Needed Work (Remaining User-Fillable Placeholders & Deployment Prep)

All real personal, technical, IEEE, achievement, and personal-studio content from `portfolio_content_update.md` has been applied across all 5 HTML pages (including SEO disambiguation `<title>`/`<meta name="description">` tags and strict privacy hygiene with zero street address or phone number). Only these explicit user-fillable placeholders remain:

### High Priority — Owner-Specific Links & Media Slots
1. **Email & LinkedIn Placeholders (`index.html`, `#contact-popover`):**
   - Replace `[REPLACE_WITH_YOUR_EMAIL]` (`mailto:[REPLACE_WITH_YOUR_EMAIL]`) with your real email address.
   - Replace `[REPLACE_WITH_YOUR_LINKEDIN_URL]` with your real LinkedIn profile URL.
2. **Exact GitHub Repo URLs (`tech.html`, Cards 3 & 4):**
   - Search for `<!-- REPLACE_WITH_EXACT_REPO_URL -->` in `tech.html` and swap `https://github.com/rayen-said?tab=repositories` for the direct repository links of **Quantized YOLOv8n Robotic Deterrent** and **Dual-Mode HTTP & WebSocket Server**.
3. **Spotify Playlist Embed URL (All 5 HTML files):**
   - Search for `<!-- REPLACE_WITH_YOUR_SPOTIFY_PLAYLIST_EMBED_URL -->` in `index.html`, `tech.html`, `ieee.html`, `achievements.html`, and `personal.html` and swap the placeholder embed URL for your curated Spotify playlist embed URL.
4. **Original Painting Photos (`personal.html`, Painting Mini-Gallery):**
   - Add `assets/painting-1.jpg`, `assets/painting-2.jpg`, and `assets/painting-3.jpg` and uncomment the pre-styled `<img>` tags inside the 3 matted picture frames (`Canvas Studies`, `Color & Contrast`, `Studio Sketches`) whenever ready (clean SVG canvas fallback artwork renders in the meantime with zero 404s).

### Medium Priority — Polish & Deployment Prep
5. **Social & OpenGraph Tags (All 5 HTML pages):**
   - Add OpenGraph (`og:title`, `og:description`, `og:image`, `og:url`) and Twitter Card metadata plus a social preview banner image before sharing the live link.
6. **Cross-Device & Browser QA:**
   - Verify touch interaction on physical iOS Safari and Android Chrome (mobile stacking of the 3-layer hero card, tap-to-focus on F1 gantry / vinyl crate / 3D driver flip cards, and graceful non-VT fallback in Firefox/older Safari).
7. **Deployment Directory Hygiene:**
   - Before deploying publicly (GitHub Pages, Netlify, Vercel, or Cloudflare Pages), move or exclude planning/reference files (`tree-reference.jpeg`, root duplicate `profile_pic.webp`, `prompt.md`, `*_specification.md`, `context.md`) from the production bundle if you don't want them publicly accessible at the web root.
