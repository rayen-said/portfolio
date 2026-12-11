# Tree Visual Upgrade: 3D Kinetic Architectural Tree (Pure HTML, CSS & Inline SVG)

## 1. Design Philosophy & Visual Direction

Replace the current thin, bare tree lines with a **lively, sculpted 3D Kinetic Architectural Tree** on a pitch-black matte canvas (`#06070A`).

Instead of organic sketchy lines, this tree is built from **crisp, faceted low-poly geometry, glowing wireframes, metallic gold planes, and aerodynamic carbon-fiber/brushstroke ribbons** rising from a sleek mechanical pedestal. Each of the 4 branches embodies the exact material, color, and iconography of the workspace it leads to—while keeping the surrounding canvas pitch-black, clean, and uncluttered.

## 2. Stage & Canvas Styling

* **Background:** Pitch-black matte (`#06070A`) with a very faint `40px × 40px` architectural coordinate grid (`rgba(255, 255, 255, 0.03)`).
* **Header:** Centered uppercase title (`THE LIVING PORTFOLIO TREE`) with tracked monospace subtitle (`3D KINETIC ARCHITECTURAL INSTALLATION // SELECT A GLOWING NODE TO ENGAGE`).
* **Base Pedestal:** Center-bottom dark gunmetal/obsidian **mechanical gear pedestal** (`#161920` with crisp `1px` `#2D333B` bevels and a subtle perspective floor grid underneath) that anchors the tree's roots.
* **Persistent Controls:** Keep the bottom-center hint pill (`CLICK ANY NODE TO ENGAGE THEME`) and the bottom-right pure-HTML `<details>` Spotify dock (`NOW PLAYING // Studio Playlist`).

## 3. Multi-Layered Pure-CSS 3D & Inline SVG Architecture

To achieve real 3D depth with **0% JavaScript**, split the tree inside `#tree-stage` (`perspective: 1200px`) into **3 stacked `translateZ` layers** inside `.tree-rig` (`transform-style: preserve-3d`):

1. **Depth Layer (`translateZ(-30px)`):** Ambient radial color halos behind each branch + faint micro-details (binary columns, constellation lines, subtle floor shadow).
2. **Core Sculpted Tree Layer (`translateZ(0px)`):** A master inline `<svg viewBox="0 0 1400 800">` containing:
   * The **mechanical pedestal** at the bottom center.
   * The **central faceted trunk** made of sharp, overlapping `<polygon>` shards in matte charcoal/gunmetal (`#1C2128`, `#262C36`) with crisp silver/white edge highlights (`rgba(255,255,255,0.22)`).
   * The **4 thematic branches** (detailed below), each wrapped in its own `<g class="branch-group branch-*">` so CSS `:has()` can brighten an entire branch when its node is hovered.
3. **Floating UI & Relic Layer (`translateZ(45px)`):** The 4 interactive `<label for="view-*">` glowing diamond nodes, their frosted-glass title cards, and small floating thematic SVG relics gently bobbing with out-of-phase `@keyframes float`.

## 4. Branch-by-Branch Visual Specifications

### Branch 1 (Top-Left): `01 // PROJECTS & TECH`
* **Material & Geometry:** Translucent **ice-blue / cyan (`#38BDF8`) faceted polygonal crystal & wireframe** branch extending up-left from the trunk, with crisp PCB/circuit-trace twigs branching off.
* **Branch-Specific Floating Cues:**
  * A sleek mini wireframe terminal window (`<>`, `</>`) glowing in cyan.
  * Monospace `{...}` code snippet and faint vertical binary matrix columns (`0100101`).
  * A small floating 3D isometric wireframe cube.
* **Interactive Node:** Glowing cyan diamond (`#38BDF8`) paired with a matte dark card (`border: 1px solid rgba(56, 189, 248, 0.45)`): `01 // PROJECTS & TECH` — *Terminal Workspace & Tech Stack*.

### Branch 2 (Top-Right): `02 // IEEE & VOLUNTEERING`
* **Material & Geometry:** Deep **IEEE Blue (`#00629B`) low-poly faceted triangles** outlined with crisp **metallic gold (`#F5A623`) wireframe edges**.
* **Branch-Specific Floating Cues:**
  * Floating faceted blue-and-gold crystal diamonds.
  * A geometric constellation / global network mesh connecting glowing gold nodes.
  * A subtle IEEE kite-inspired geometric emblem.
* **Interactive Node:** Glowing gold-and-blue diamond paired with a matte dark card (`border: 1px solid rgba(0, 98, 155, 0.65)`): `02 // IEEE & VOLUNTEERING` — *Leadership, Societies & Global Grid*.

### Branch 3 (Bottom-Left): `03 // ACHIEVEMENTS`
* **Material & Geometry:** Sculpted **metallic champagne-gold (`#D4AF37` to `#F3E5AB`) faceted polygonal branch** with crisp geometric shadows and small stylized gold laurel leaves.
* **Branch-Specific Floating Cues:**
  * A sharp golden trophy icon framed by a laurel wreath perched above the branch.
  * Minimalist translucent gold dossier / plaque wireframes floating near the node.
  * Tiny 4-point gold star glints.
* **Interactive Node:** Glowing warm-gold diamond paired with a matte dark card (`border: 1px solid rgba(212, 175, 55, 0.5)`): `03 // ACHIEVEMENTS` — *Editorial Honors & Dossiers*.

### Branch 4 (Bottom-Right): `04 // PERSONAL & PASSIONS`
* **Material & Geometry:** A dynamic, sweeping **carbon-fiber weave ribbon** (using an SVG `<pattern>` diagonal weave) intertwined with vibrant **Rosso Corsa red (`#DC0000`) painterly brushstroke arcs**.
* **Branch-Specific Floating Cues:**
  * A stylized **F1 racing helmet** and **checkered racing flags** along the upper curve.
  * Bold italic motorsport numbers (`44`, `16`) and a subtle **paintbrush** accent.
  * Sleek **vinyl record + red album sleeve** near the lower-right tip, plus subtle FC Barcelona / Club Africain color cues.
* **Interactive Node:** Glowing Rosso Corsa red diamond paired with a matte dark card (`border: 1px solid rgba(220, 0, 0, 0.55)`): `04 // PERSONAL & PASSIONS` — *Studio, F1, Art & Vinyl Crate*.

## 5. Pure-CSS Hover & Click Interactivity (`:has()`)

* **Branch Hover Illumination:** Use CSS `:has()` so hovering any node illuminates its entire corresponding SVG branch:
  ```css
  #tree-stage:has(.node-tech:hover) .branch-tech {
    filter: drop-shadow(0 0 14px rgba(56, 189, 248, 0.85));
    transform: translateZ(12px);
  }
  ```
  *(Repeat for `.branch-ieee`, `.branch-achievements`, and `.branch-personal` with their respective accent colors.)*
* **Ambient Life:** Add subtle, slow `@keyframes` pulse on the diamond nodes and gentle `translateY(±4px)` float on the small thematic relics (terminal, trophy, helmet, IEEE crystals) so the tree feels alive without being distracting.
* **Click-to-Explode Integration:** Clicking any glowing node triggers the existing Phase 3 `:has(#view-*:checked)` state machine, exploding the workspace cards outward while keeping the clicked branch's glowing faceted tendrils visible behind the cards.

## 6. Implementation Checklist for `agy`

1. Replace the old bare tree SVG with the new **faceted polygonal trunk, mechanical pedestal, and 4 thematic branches** inside `<svg viewBox="0 0 1400 800">`.
2. Add the SVG `<defs>` gradients (cyan crystal, IEEE blue/gold, metallic champagne gold, carbon-fiber `<pattern>`, and Rosso Corsa red) plus subtle glow `<filter>` definitions.
3. Place the floating micro-relics (terminal wireframe, IEEE constellation/diamonds, gold trophy/plaques, F1 helmet/flags/`44`/`16`/vinyl) on the `translateZ(45px)` layer with gentle CSS float animations.
4. Wire `:has(.node-*:hover)` so hovering each glowing corner node lights up its entire branch before clicking into the Phase 3 universe.
5. Verify 0% JavaScript, clean responsiveness across viewports, and `@media (prefers-reduced-motion: no-preference)` guards.