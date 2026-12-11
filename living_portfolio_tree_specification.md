# Project Specification: The Living Portfolio Tree (Pure HTML & CSS)

## 1. Project Overview & Core Goals
Build an interactive, multi-themed personal portfolio structured as a **Living Portfolio Tree** using **strictly HTML5 and CSS3 (0% JavaScript)**. 

The portfolio traces the owner's journey along a central vertical trunk that branches into four distinct visual "biomes" (Technical Projects, IEEE & Volunteering, Achievements, and Personal/Hobbies/Marking Points). It must feel like a modern, interactive web application by leveraging modern native HTML/CSS capabilities: CSS 3D transforms, `:has()` state management, native HTML Popovers, `<details>`/`<summary>` drawers, scroll-driven animations, and a pure-HTML Spotify playlist dock.

### Primary Goals
1. **Zero JavaScript:** No `<script>` tags, no inline JS event handlers (`onclick`, etc.), and no JS libraries. All interactivity (filtering, modals, 3D flips, accordions, audio dock) must be 100% declarative HTML & CSS.
2. **True 3D Spatial Depth:** Use CSS 3D (`perspective`, `transform-style: preserve-3d`, `translateZ`, `rotateX/Y`, `backface-visibility: hidden`) for tactile, intentional interactions (flip cards, tilted HUDs, layered parallax).
3. **Distinct Branch Biomes:** Each of the 4 branches must have its own scoped CSS custom properties (color palette, typography, surface texture, and UI motif) while remaining cohesive along the central tree trunk.
4. **Rich Personalization & Easter Eggs:** Seamlessly integrate all specified personal hobbies, F1, football, and music references as subtle, discoverable interactive elements.
5. **Accessibility & Performance:** Semantic HTML5, keyboard-navigable (`:focus-visible`), responsive across desktop and mobile, and wrapped in `@media (prefers-reduced-motion: no-preference)` for heavy 3D/scroll animations.

---

## 2. Strict Technical Constraints
* **Allowed Technologies:** HTML5, CSS3 (Grid, Flexbox, Custom Properties, `:has()`, `animation-timeline: view()/scroll()`, `clip-path`, `backdrop-filter`, 3D Transforms, `@view-transition`, HTML Popover API, `<details>`/`<summary>`, `<iframe>` for Spotify).
* **Forbidden Technologies:** JavaScript, TypeScript, CSS preprocessors requiring a build step (keep it clean vanilla CSS, or modular CSS imported via `@import` / `<link>`).
* **Browser Target:** Modern Chromium/Firefox/Safari with graceful fallbacks for `animation-timeline` so content remains visible if unsupported.

---

## 3. Recommended File Structure
```text
/
├── index.html               # Semantic structure, tree trunk, 4 branches, popovers, Spotify dock
├── styles/
│   ├── reset.css            # Modern CSS reset & base typography
│   ├── tokens.css           # Global variables & scoped theme tokens for all 4 branches
│   ├── tree-layout.css      # Central trunk grid, branch connectors, :has() filter logic, scroll animations
│   ├── branch-tech.css      # Futuristic Terminal / HUD styling & 3D tilted windows
│   ├── branch-ieee.css      # IEEE & IEEE Day motifs, timeline nodes, <details> drawers
│   ├── branch-achieve.css   # Neutral editorial gallery & native Popover modals
│   ├── branch-personal.css  # Painting canvas, F1 telemetry, Football badges, 3D Vinyl Music crate
│   └── spotify-dock.css     # Fixed collapsible <details> Spotify player styling
└── assets/                  # Placeholder SVGs/images (artwork, project thumbnails, icons)
```

---

## 4. Core Architecture: The Tree & Navigation

### 4.1 The Central Trunk & Growing Branches
* **Desktop Layout:** CSS Grid (`1fr 6px 1fr`) where the center column is the **Tree Trunk**.
* **Dynamic Trunk Gradient:** The trunk uses a vertical `linear-gradient` that smoothly transitions through each branch's signature accent color as the user scrolls from top to bottom.
* **Branch Connectors:** Cards alternate left and right of the trunk. Use `::before` and `::after` pseudo-elements to draw angled/curved branch lines connecting each card to a glowing circular node on the trunk.
* **Scroll-Driven Growth:** Apply `animation-timeline: view()` to branch nodes so cards unfold in 3D (`rotateY` / `translateZ`) and fade in as they enter the viewport.
* **Mobile Layout:** Collapse to a single-column tree with the trunk pinned to the left edge (`24px 1fr`).

### 4.2 Pure-CSS Branch Filter (Zero-JS State)
* Place a sticky/floating navigation bar (Root Dock) at the top or bottom using hidden `<input type="radio" name="branch-filter">` controls with styled `<label>` buttons:
  * `All Branches` (default)
  * `Tech & Projects`
  * `IEEE & Volunteering`
  * `Achievements`
  * `Personal & Easter Eggs`
* Use `:has(#filter-tech:checked)` on the root container to hide non-matching branches cleanly with smooth transitions.

---

## 5. Branch-by-Branch Design & Feature Specifications

### Branch 1: Projects & Technical (`#branch-tech`)
* **Theme:** Terminal-like UI with stylized futuristic HUD elements.
* **Palette:** Deep obsidian (`#070B12`), dark slate (`#0F172A`), neon cyan (`#00F0FF`), terminal emerald (`#10B981`).
* **Typography:** Monospace (`JetBrains Mono` / `Fira Code` fallback) for headers, paths, and metadata.
* **Visual & 3D Details:**
  * Subtle CRT scanline overlay (`repeating-linear-gradient`) and chamfered card corners using `clip-path: polygon(...)`.
  * Terminal window headers (`~/projects/project-name.sh`, status dots, blinking CSS-only cursor `_`).
  * **3D Interaction:** Project cards sit at a subtle 3D tilt (`perspective: 1000px`, `rotateY(±6deg)`) and smoothly flatten + elevate (`translateZ(20px)`) on hover, with a neon wireframe border glow.
  * Tech stack badges styled as CLI flags (e.g., `--esp32`, `--nextjs`, `--spring-boot`).

### Branch 2: IEEE & Volunteering Journey (`#branch-ieee`)
* **Theme:** Inspired directly by the **IEEE logo** and **IEEE Day logo**.
* **Palette:** Classic IEEE Blue (`#00629B`), deep navy (`#002855`), IEEE Day energetic teal (`#00A99D`), and warm gold (`#F5A623`).
* **Visual & 3D Details:**
  * Geometric diamond/kite SVG or CSS `clip-path` motifs referencing the IEEE logo, paired with subtle global network gridlines in the background.
  * Sub-timeline of volunteering milestones, leadership roles, conferences, and workshops.
  * **Pure-CSS Interactivity:** Native `<details>` and `<summary>` drawers for each milestone so visitors can expand event stories, impact metrics, and photos without cluttering the trunk.
  * Pure-CSS pulsing "global node" pins (`@keyframes pulse`) marking international/local events.

### Branch 3: Achievements (`#branch-achievements`)
* **Theme:** Neutral, refined editorial gallery styling (creates visual breathing room between IEEE and Personal).
* **Palette:** Warm alabaster/stone (`#F4F3EF`) or matte neutral charcoal (`#1C1C1E`), crisp 1px hairline borders (`#D6D3CD`), muted bronze/slate accents.
* **Typography:** High-contrast editorial serif headings paired with clean sans-serif body text.
* **Visual & 3D Details:**
  * Minimalist, structured award/certification cards with generous whitespace.
  * **Native HTML Popovers:** Each achievement card has a button (`popovertarget="achieve-modal-1"`) that opens a native `<div id="achieve-modal-1" popover>` modal with backdrop blur (`::backdrop`) showing full details, dates, and context—zero JavaScript.

### Branch 4: Personal, Key Marking Points, Hobbies & Easter Eggs (`#branch-personal`)
* **Theme:** Tactile Studio / Creative Scrapbook.
* **Palette:** Textured studio canvas background (subtle CSS radial-gradient paint splatters & warm paper tones) mixed with dark vinyl and vibrant club/racing accents.
* **Key Marking Points:** Timeline/milestone cards highlighting formative personal moments.
* **Required Hobbies & Easter Eggs (ALL must be implemented):**

  1. **Painting:**
     * Subtle CSS `radial-gradient` brushstroke/splatter accents in the section background.
     * Mini gallery cards styled with realistic picture-frame matting (`box-shadow` layers) to display artwork/sketches.

  2. **Formula 1 Passion (`F1`, `Ferrari`, `Red Bull`, `LH44`, `CL16`, `MV33`):**
     * **5-Red-Lights Start Gantry:** A pure-CSS mini F1 starting gantry at the top of the Personal branch. Hovering triggers a sequential `@keyframes` animation lighting up the 5 red lights and then snapping them off ("Lights out and away we go").
     * **Pit Wall / Telemetry Widget:** A stylized telemetry card with a CSS radio-button livery toggle between **Scuderia Ferrari** (Rosso Corsa `#DC0000` + Giallo Modena `#FFF200`) and **Oracle Red Bull Racing** (Navy `#0600EF` + Red `#FF1801` + Yellow `#FFD700`).
     * **Driver Number 3D Flip Badges (`LH44`, `CL16`, `MV33`):** Three interactive 3D flip badges (`transform-style: preserve-3d`). Front shows the stylized racing number (`44`, `16`, `33`); hovering/focusing flips 180° to reveal driver-themed color accents and a short personal F1 tribute/quote.

  3. **Football Clubs (`FC Barcelona`, `Club Africain`):**
     * **FC Barcelona:** A Blaugrana (`#004D98` & `#A50044`) striped accent ribbon or interactive 3D crest-inspired badge tucked into a key marking point; hovering reveals a pure-CSS tooltip reading *"Més que un club"*.
     * **Club Africain:** A crisp Red & White (`#E30613` & `#FFFFFF`) diagonal-stripe badge/banner easter egg with hover glow and tribute caption.

  4. **Music & Favorite Artists (`Tame Impala`, `KTYB`, `The Alchemist`, `Travis Scott`, `Cactus Jack`, `Kanye West`, `Kendrick Lamar`):**
     * **CSS 3D Vinyl Crate / Record Wall:** A grid of square album/artist sleeves. On hover, a pure-CSS **spinning vinyl record** (`conic-gradient` grooves + center label + `@keyframes spin`) slides smoothly out from behind the sleeve.
     * Include dedicated, distinctively styled sleeves/cards for each artist:
       * **Tame Impala:** Iridescent, flowing `Currents`-inspired CSS wave gradients.
       * **Travis Scott / Cactus Jack:** Earthy desert brown/olive palette with distressed Cactus Jack-inspired badge styling.
       * **KTYB:** Bold, high-contrast underground/Tunisian hip-hop cassette or vinyl sleeve aesthetic.
       * **The Alchemist:** Gritty, vintage sample-digging / 45rpm record label aesthetic.
       * **Kanye West:** Minimalist, high-fashion album-era color palette block.
       * **Kendrick Lamar:** Sharp, editorial monochrome/crimson typography sleeve.
     * Each sleeve supports a 3D flip or hover reveal showing a favorite track or lyric snippet.

---

## 6. Pure-HTML Spotify Playlist Player Dock
* **Requirement:** Working Spotify playlist player using **zero JavaScript**.
* **Implementation:**
  * Dock a fixed `<details class="spotify-dock">` element in the bottom-right corner (`position: fixed; bottom: 1.5rem; right: 1.5rem; z-index: 1000;`).
  * Style `<summary>` as a sleek, floating **mini spinning vinyl / "Now Playing" pill** with a subtle pulse indicator.
  * Inside `<details>`, place a standard Spotify Embed `<iframe>` (using a placeholder playlist URL clearly marked with `<!-- REPLACE_WITH_YOUR_SPOTIFY_PLAYLIST_URL -->`, `loading="lazy"`, `allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"`).
  * Clicking `<summary>` natively expands/collapses the player so visitors can listen while exploring the tree.

---

## 7. Phased Implementation Milestones for `agy`

### Milestone 1: Foundation, Tokens & Tree Skeleton
* **Tasks:**
  * Create the folder structure and link all stylesheets in `index.html`.
  * Define all CSS Custom Properties in `tokens.css` for the 4 branch themes.
  * Build the semantic HTML hero (Tree Canopy/Roots intro) and the central vertical trunk grid (`1fr 6px 1fr`) with responsive mobile fallback.
  * Implement the pure-CSS `:has()` + radio button Branch Filter dock.
* **Acceptance Criteria:** Page renders cleanly on desktop and mobile; clicking filter pills smoothly isolates each branch with zero JS.

### Milestone 2: Branch 1 (Futuristic Terminal) & Branch 2 (IEEE)
* **Tasks:**
  * Build the Futuristic Terminal project cards with chamfered corners, scanlines, blinking CSS cursor, and 3D tilt-on-hover.
  * Build the IEEE & Volunteering branch with IEEE Blue/IEEE Day teal-gold accents, diamond/kite motifs, pulsing timeline nodes, and expandable `<details>` event drawers.
* **Acceptance Criteria:** Terminal cards tilt and flatten smoothly in 3D; IEEE `<details>` drawers open/close cleanly and visually reflect IEEE/IEEE Day branding.

### Milestone 3: Branch 3 (Neutral Achievements) & Native Popovers
* **Tasks:**
  * Build the Neutral Editorial gallery section for Achievements.
  * Implement native HTML `popover` modals (`popover` + `popovertarget`) with styled `::backdrop` blur for inspecting achievement details.
* **Acceptance Criteria:** Clicking any achievement opens a centered, accessible modal that closes via Escape key or clicking outside—zero JS.

### Milestone 4: Branch 4 (Personal, Painting, F1, Football & Music Easter Eggs)
* **Tasks:**
  * Style the studio canvas background and framed painting showcase cards.
  * Build the F1 5-red-lights gantry, Ferrari/Red Bull telemetry toggle, and 3D flip badges for `LH44`, `CL16`, and `MV33`.
  * Add the FC Barcelona and Club Africain interactive easter egg badges.
  * Build the 3D Vinyl Crate with slide-out spinning records for Tame Impala, KTYB, The Alchemist, Travis Scott / Cactus Jack, Kanye West, and Kendrick Lamar.
* **Acceptance Criteria:** Every single named entity/easter egg is present, interactive on hover/focus/click, and uses pure CSS 3D/animations.

### Milestone 5: Pure-HTML Spotify Dock, Scroll Animations & Polish
* **Tasks:**
  * Implement the fixed `<details>` Spotify playlist dock in the bottom-right corner.
  * Add scroll-driven 3D reveal animations (`animation-timeline: view()`) with `@supports` and `@media (prefers-reduced-motion: no-preference)` guards.
  * Verify keyboard navigation (`Tab`, `Enter`, `Space`, `Escape`), contrast ratios, and zero console errors / zero JavaScript.
* **Acceptance Criteria:** Complete site passes W3C HTML/CSS validation, works smoothly without JS, and delivers a cohesive, standout portfolio experience.