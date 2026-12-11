Refactor the **Living Portfolio Tree** from a single-page `:has()` radio-input architecture into a clean **multi-page HTML & CSS website** using **Cross-Document View Transitions** (100% pure HTML and CSS, zero JavaScript).

### 1. Target File Structure
Split the project into 5 HTML pages and clean modular stylesheets:
- `index.html` — Hero Intro + Holographic Profile Card + Sticky Scroll Fly-Through + the 3D Living Portfolio Tree (`id="tree"`).
- `tech.html` — **01 // Projects & Tech** (GitHub Dark theme, floating language SVGs, grid, terminal project cards with GitHub links).
- `ieee.html` — **02 // IEEE & Volunteering** (IEEE Blue theme, floating IEEE & society SVGs, timeline/milestone cards).
- `achievements.html` — **03 // Achievements** (Warm White & Gold theme, floating gold accents, museum-plaque cards & popovers).
- `personal.html` — **04 // Personal & Passions** (Sporty/Artsy Red theme, carbon-fiber/brushstroke texture, floating F1/football/art SVGs, 3D vinyl flip cards & easter eggs).
- `styles/shared.css` — Global resets, CSS variables, `@view-transition` rules, shared 3D card/float keyframes, and the docked `<details>` Spotify player.
- `styles/landing.css` — Hero intro, holographic profile card, sticky scroll fly-through, and 3D tree styles.
- `styles/universes.css` (or one CSS file per universe) — Scoped background textures, floating SVG layers, tree branch fragments, and custom scrollbars for each of the 4 subpages.

### 2. Replace Radio-Input State Machine with Real Links
- Remove the hidden `<input type="radio">` elements (`#view-tree`, `#view-tech`, etc.) and `:has(#view-*:checked)` view-switching rules.
- Convert the 4 glowing interactive tree nodes on `index.html` from `<label>` elements into standard `<a>` links (`href="tech.html"`, `href="ieee.html"`, `href="achievements.html"`, `href="personal.html"`), keeping their exact 3D positioning, glow, and hover illumination intact.
- On every subpage (`tech.html`, `ieee.html`, `achievements.html`, `personal.html`), replace the back-to-tree `<label>` with `<a href="index.html#tree" class="back-to-tree">← Back to Tree</a>` so returning lands directly on the 3D tree without forcing the user to re-scroll the hero intro.
- Include the pure-HTML `<details>` Spotify player dock on `index.html` and all 4 subpages.

### 3. Smooth Cross-Document View Transitions (Zero JS)
- Add `@view-transition { navigation: auto; }` at the top of `css/shared.css` and link `shared.css` on every HTML page.
- **Node-to-Page Morphing:** Assign matching `view-transition-name` properties between each tree node on `index.html` and the corresponding header/title badge on its destination page:
  - `view-transition-name: portal-tech;`
  - `view-transition-name: portal-ieee;`
  - `view-transition-name: portal-achievements;`
  - `view-transition-name: portal-personal;`
- **3D Portal Root Transition:** Style `::view-transition-old(root)` and `::view-transition-new(root)` with a crisp `0.45s cubic-bezier(0.16, 1, 0.3, 1)` zoom-and-fade transition so navigating between the tree and a universe feels like diving into a 3D space.

### 4. Preserve Exploding 3D Cards & Theme Scrollbars
- **Auto-Explode on Page Load:** Since `:has(:checked)` is removed, trigger the 3D card explosion automatically when each subpage loads using `@keyframes card-explode` (from `translate3d(0, 0, -250px) scale(0.25); opacity: 0;` to resting 3D coordinates) with staggered `animation-delay` (`0.08s`, `0.16s`, `0.24s`, `0.32s`), followed smoothly by the continuous subtle 3D floating idle animation.
- **Persistent Tree Branch Fragments:** Keep each universe's glowing tree branch SVG fragments anchored behind the cards at `translateZ(-40px)`.
- **Scoped Custom Scrollbars:** Apply each universe's custom theme-matched scrollbar directly to `html` / `body` on its respective page (cleanly isolated with zero cross-page selector conflicts).
- Wrap all animations and view transitions in `@media (prefers-reduced-motion: no-preference)` for accessibility.

Verify that all links, hover states, popovers, 3D flip cards, and View Transitions work cleanly when served via Live Server (`http://127.0.0.1:5500`).