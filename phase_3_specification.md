# Phase 3 Specification: Exploding 3D Universes, Floating Backdrops & Custom Scrollbars (Pure HTML & CSS)

## 1. Objective

Elevate the 3D Portfolio Tree from static panels into **four distinct, atmospheric 3D universes**—still using **100% pure HTML5 and CSS3 (0% JavaScript)**.

When a user clicks any of the 4 glowing corner nodes on the 3D tree:
1. The view **explodes outward** from the center into floating 3D cards with staggered spring timing.
2. **Parts of the 3D tree remain visible** (modular glowing branch tendrils anchored behind the cards at `translateZ(-40px)`) so the cards feel suspended on the tree's limbs.
3. Each section transforms into its own **custom-textured universe** with ambient floating SVG icons drifting in the background.
4. Each section's **scrollbar is custom-styled** to match its exact theme.

---

## 2. Core 3D Mechanics (Zero-JS)

### 2.1 The 3D "Explode" Transition
* **Collapsed State (Default):** Every `.float-card` inside an inactive `.branch-panel` starts clustered at the center and pushed deep along the Z-axis:
  ```css
  .branch-panel .float-card {
    opacity: 0;
    transform: translate3d(0, 0, -260px) scale(0.28) rotateX(14deg);
    transition:
      transform 0.75s cubic-bezier(0.16, 1, 0.3, 1),
      opacity 0.45s ease-out;
  }
  ```
* **Exploded State (When `:has(#view-*:checked)` is active):** Cards burst outward to their final grid positions with staggered delays (`nth-child(1)` -> `0.05s`, `nth-child(2)` -> `0.12s`, `nth-child(3)` -> `0.19s`, `nth-child(4)` -> `0.26s`, etc.):
  ```css
  body:has(#view-tech:checked) #panel-tech .float-card {
    opacity: 1;
    transform: translate3d(0, 0, 0) scale(1) rotateX(0deg);
  }
  ```

### 2.2 Persistent Tree Branch Fragments
* Do **not** completely hide the tree when a node is clicked.
* Split the tree SVG/rig into the central trunk and **4 modular branch-fragment overlays** (`pointer-events: none; position: fixed; inset: 0;`).
* When a section opens, scale the main tree rig outward (`scale(1.18) translateZ(-90px)`) and keep the active branch's glowing tendrils illuminated behind the cards (`opacity: 0.35; transform: translateZ(-40px)`), visually tethering the floating cards to the tree.

### 2.3 Continuous 3D Floating Cards
* Once exploded into view, apply a subtle, out-of-phase `@keyframes card-float` animation to each card (`translateY(±6px)` and `rotateX/Y(±1.5deg)` over `5s–7s`, with varied `animation-delay` per card).
* **Hover Lock:** On `:hover` or `:focus-within`, smoothly pause the float and pull the card forward (`animation-play-state: paused; transform: translateZ(36px) scale(1.02);`) so text and links are effortless to read and click.

---

## 3. The 4 Thematic Universes

> **Readability & Performance Guardrail:** All floating background SVGs MUST live inside a dedicated `.universe-backdrop` (`position: fixed; inset: 0; pointer-events: none; overflow: hidden; z-index: 0;`) with `opacity` capped between `0.08` and `0.20` and a subtle `filter: blur(0.5px)` on deeper layers. Only animate the active section's backdrop.

### Universe 1: Tech & Projects (`#panel-tech` — GitHub Theme Inspo)
* **Background & Texture:**
  * Deep GitHub Dark Canvas (`#0D1117`).
  * Crisp `40px × 40px` CSS coordinate grid overlay (`linear-gradient(to right, rgba(48, 54, 61, 0.35) 1px, transparent 1px), linear-gradient(to bottom, rgba(48, 54, 61, 0.35) 1px, transparent 1px)`).
* **Floating Glowing Background Logos:**
  * Inline SVG programming language & framework icons drifting slowly at staggered Z-depths with soft color-matched `drop-shadow` glows: **C/C++**, **Python**, **Java**, **TypeScript/JS**, **Go**, **React**, **Flutter**, and **Git**.
* **Card Styling:**
  * GitHub-inspired terminal/repository cards: `#161B22` matte surface, `1px solid #30363D` border (brightening to `#38BDF8` / `#58A6FF` on hover), `backdrop-filter: blur(10px)`.
  * Top terminal/repo bar (`~/projects/repo-name`), language color indicator dots, monospace tech stack pills, and a pinned **GitHub Repository link** at the bottom of every card.

### Universe 2: IEEE & Volunteering (`#panel-ieee` — IEEE Blue Heritage)
* **Background & Texture:**
  * Rich IEEE Blue gradient (`#00629B` transitioning into deep `#003354`).
  * Subtle CSS technical dot-matrix / circuit-board trace pattern (`radial-gradient(rgba(255, 255, 255, 0.08) 1px, transparent 1px)` at `24px` spacing).
* **Floating Glowing Background Logos:**
  * Clean, glowing white/cyan outline SVGs of the **IEEE Kite Logo**, **IEEE Day emblem**, and **IEEE Technical Societies** (**PES**, **IAS**, **IES**, **Computer Society**, **RAS**, **WIE**) floating across the backdrop.
* **Card Styling:**
  * Translucent deep-blue glass cards (`rgba(0, 32, 56, 0.72)`, `backdrop-filter: blur(14px)`), crisp `1px solid rgba(245, 166, 35, 0.35)` (IEEE Day gold) or `rgba(56, 189, 248, 0.3)` hairline borders, pulsing global node indicators, and native `<details>`/`<summary>` drawers for volunteering milestones.

### Universe 3: Achievements (`#panel-achievements` — White & Gold Commemorative)
* **Background & Texture:**
  * Warm Alabaster White (`#FAF8F5`) with a subtle champagne-gold radial vignette (`radial-gradient(circle at top, rgba(212, 175, 55, 0.12), transparent 65%)`) and a fine CSS paper-grain texture.
* **Floating Background Accents:**
  * Minimalist metallic gold (`#D4AF37`) geometric SVG accents—thin rotated diamond frames, subtle laurel/ribbon line art, and soft star/flare glints drifting slowly behind the cards.
* **Card Styling:**
  * Museum-plaque editorial cards: pure `#FFFFFF` surface, `1px solid rgba(212, 175, 55, 0.45)` borders, soft warm elevation shadows (`0 12px 32px rgba(138, 109, 29, 0.08)`), classic dark ink (`#18181B`) serif headings, and native HTML **Popovers** (`popover` + `popovertarget`) for full award/certificate details.

### Universe 4: Personal & Passions (`#panel-personal` — Sporty / Artsy Red)
* **Background & Texture:**
  * Deep Rosso Corsa Red gradient (`#A60B12` to `#4A0407`) layered with a subtle CSS **carbon-fiber diagonal weave** (`repeating-linear-gradient`) and faint painterly radial washes for the artsy/sporty blend.
* **Floating Background Cues (ALL Required):**
  * Stylized, low-opacity floating inline SVGs drifting across the red backdrop:
    * **Paintbrush** & subtle paint-splatter silhouettes (representing painting).
    * **F1 Racing Helmet** & **F1 logo / checkered flag** motifs.
    * **Motorsport Cues:** Apex curb stripes, racing line arcs, and faint monospace sector markers (`LH44`, `CL16`, `MV33`).
    * **Football Club Motifs:** Stylized **FC Barcelona** (Blaugrana crest/stripe cue) and **Club Africain** (Red & White diagonal crest/banner cue).
* **Card Styling & Preserved Easter Eggs:**
  * High-contrast carbon-dark (`rgba(16, 12, 14, 0.84)`) and gallery-matted 3D flip cards (`backdrop-filter: blur(12px)`).
  * Preserve all interactive easter eggs inside the cards:
    * **F1 5-Red-Lights Start Gantry** + **Ferrari / Red Bull** telemetry toggle + **3D Flip Badges** (`LH44`, `CL16`, `MV33`).
    * **FC Barcelona** (*"Més que un club"* hover reveal) & **Club Africain** badges.
    * **Painting** framed mini-gallery cards.
    * **3D Vinyl Crate** with slide-out spinning records for **Tame Impala**, **KTYB**, **The Alchemist**, **Travis Scott / Cactus Jack**, **Kanye West**, and **Kendrick Lamar**.

---

## 4. Custom Theme-Matched Scrollbars (MANDATORY)

Every scrollable `.branch-panel` (and the root page) MUST have a custom scrollbar tailored to its universe. Implement **both** standard CSS (`scrollbar-width`, `scrollbar-color`) and WebKit pseudo-elements (`::-webkit-scrollbar`, `::-webkit-scrollbar-track`, `::-webkit-scrollbar-thumb`, `::-webkit-scrollbar-thumb:hover`):

| Section / Panel | Track Color | Thumb Color | Thumb Hover Color | Style Detail |
| :--- | :--- | :--- | :--- | :--- |
| **Base 3D Tree (`html`/`body`)** | `#0A0C10` | `#262C36` | `#484F58` | Thin (`6px`), subtle matte |
| **Tech (`#panel-tech`)** | `#0D1117` | `#30363D` with `1px` `#58A6FF` border | `#58A6FF` (GitHub Blue) | `8px` wide, crisp rounded pill |
| **IEEE (`#panel-ieee`)** | `#002845` | `#0082C8` (IEEE Cyan-Blue) | `#F5A623` (IEEE Day Gold) | `8px` wide, smooth pill |
| **Achievements (`#panel-achievements`)** | `#F2EFE9` | `#D4AF37` (Metallic Gold) | `#B59124` (Deep Gold) | `8px` wide, refined rounded pill |
| **Personal (`#panel-personal`)** | `#3A0306` | `#DC0000` (Rosso Corsa) | `#FFF200` (Ferrari Giallo / Accent) | `8px` wide, sporty sharp-rounded pill |

---

## 5. Implementation Milestones for `agy`

### Milestone 1: 3D Explode Engine & Persistent Tree Fragments
* Implement the staggered `.float-card` center-to-grid 3D burst animation (`cubic-bezier(0.16, 1, 0.3, 1)`).
* Keep modular glowing tree branch tendrils visible behind active panels at `translateZ(-40px)`.
* Add the continuous out-of-phase `@keyframes card-float` animation with `:hover` pause-and-elevate.

### Milestone 2: Tech (GitHub) & IEEE (Blue) Universes + Custom Scrollbars
* Build `#panel-tech` with the `#0D1117` `40px` grid, floating glowing programming language SVGs, GitHub-inspired terminal cards with repo links, and custom GitHub-blue scrollbar.
* Build `#panel-ieee` with the IEEE Blue gradient, dot-matrix texture, floating IEEE/society SVGs (IEEE, IEEE Day, PES, IAS, IES, CS), translucent blue glass cards, and custom IEEE Blue/Gold scrollbar.

### Milestone 3: Achievements (White & Gold) & Personal (Sporty/Artsy Red) Universes + Custom Scrollbars
* Build `#panel-achievements` with the `#FAF8F5` white & gold paper-grain backdrop, floating gold geometric/laurel SVGs, museum-plaque cards with native Popovers, and custom Gold scrollbar.
* Build `#panel-personal` with the Rosso Corsa red carbon-fiber + painterly backdrop, floating SVGs (paintbrush, helmet, F1 logo, FC Barcelona, Club Africain, motorsport cues), all F1/Football/Painting/Music 3D Vinyl easter eggs, and custom Red/Gold scrollbar.

### Milestone 4: Polish, Spotify Dock & Accessibility
* Verify the fixed pure-HTML `<details class="spotify-dock">` remains accessible (`z-index: 9999`) over all 4 universes.
* Wrap all continuous floating/explode animations in `@media (prefers-reduced-motion: no-preference)`.
* Confirm 0% JavaScript, crisp text contrast over every backdrop, and responsive behavior on mobile/tablet.