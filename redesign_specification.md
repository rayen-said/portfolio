# Redesign Specification: 3D Interactive Portfolio Tree (Pure HTML & CSS)

## 1. Objective & Why We Are Refactoring

The current build uses a flat, thin vertical line down the page and generic, overly saturated "AI-template" styling. This redesign replaces the scrolling timeline with a **Spatial 3D Tree Stage** and a **Pure-CSS `:has()` State Machine** (still **0% JavaScript**).

When the user lands on the site, they see a sleek, matte-dark 3D architectural tree with **4 glowing interactive corner nodes**. Clicking any glowing corner smoothly shifts the entire site's theme, pushes the 3D tree into the background, and opens that branch's dedicated workspace (for example, clicking the **glowing blue Tech corner** switches the site into deep terminal dark mode and opens a grid of terminal-style project cards with tech stacks and GitHub repo links).

---

## 2. Strict Anti-AI-Slop Styling Rules (MANDATORY)

`agy` MUST follow these visual constraints across every stylesheet:

1. **Silence the Base State:** On the landing 3D Tree view, the background MUST be deep matte obsidian (`#0A0C10`) with a subtle, low-opacity dot grid (`rgba(255, 255, 255, 0.03)`). **The only color on screen in the base state should be the 4 glowing corner nodes.** Color enters the UI *only* after a node is clicked.
2. **NO Generic AI Gradients:** Strictly forbid purple-to-blue gradients, cyan-to-magenta neon borders, heavy blurry outer glows on content cards, or rainbow text.
3. **Crisp Hairline Borders:** Cards and panels must use sharp `1px solid` borders with low-opacity tints (e.g., `rgba(255, 255, 255, 0.08)` or `rgba(56, 189, 248, 0.2)`), inspired by Linear, Vercel, and Raycast.
4. **Intentional Typography & Spacing:** Use generous internal padding (`24px–32px`), clean CSS Grid alignment, bright off-white headings (`#F3F4F6`), and muted slate body text (`#9CA3AF`). Use monospace (`JetBrains Mono` / `Fira Code` fallback) strictly for terminal headers, code tags, and telemetry.
5. **Zero JavaScript:** No `<script>` tags, no inline JS event handlers.

---

## 3. Core Architecture: The 3D Tree Stage & `:has()` State Machine

### 3.1 The 5-State Pure-CSS Radio Controller

Place 5 visually hidden `<input type="radio" name="app-view">` elements as direct children at the top of `<body>`:

* `#view-tree` (`checked` by default — shows the 3D Tree Stage)
* `#view-tech` (Technical Projects — Terminal Dark Mode)
* `#view-ieee` (IEEE & Volunteering — IEEE Blue/Gold Mode)
* `#view-achievements` (Achievements — Neutral Editorial Mode)
* `#view-personal` (Personal, Hobbies & Easter Eggs — Studio/F1 Mode)

### 3.2 The 3D Volumetric Tree (Replacing the Thin Line)

Remove the `2px` vertical scrolling line completely. Build `#tree-stage` as a full-viewport 3D container (`height: 100vh; width: 100vw; overflow: hidden; perspective: 1200px;`):

* **Volumetric 3D Structure:** Inside `#tree-stage`, create `.tree-rig` with `transform-style: preserve-3d;` and a subtle ambient tilt (`rotateX(8deg) rotateY(-4deg)`).
* **Layered Depth (Real 3D Thickness):** Construct the tree trunk and 4 main geometric/organic branches using **3 stacked inline `<svg>` layers** (or CSS 3D geometric planes) offset along the Z-axis:
  * Back shadow/depth layer: `transform: translateZ(-35px); opacity: 0.25;`
  * Core structural trunk/branches: `transform: translateZ(0px); stroke: rgba(255, 255, 255, 0.18);`
  * Front specular highlight layer: `transform: translateZ(20px); stroke: rgba(255, 255, 255, 0.45);`
* **4 Glowing Interactive Corner Nodes:** Position 4 `<label>` elements at the outer tips/corners of the 4 branches, elevated forward in 3D space (`transform: translateZ(60px)`). Each node is a crisp geometric diamond or orb with a tight, controlled glow and a subtle hover scale (`translateZ(80px) scale(1.08)`):
  1. **Top-Left / Tech Corner (`<label for="view-tech">`):** Glowing Ice Blue (`#38BDF8`) — Label: `01 // PROJECTS & TECH`
  2. **Top-Right / IEEE Corner (`<label for="view-ieee">`):** Glowing IEEE Blue & Gold (`#00629B` / `#F5A623`) — Label: `02 // IEEE & VOLUNTEERING`
  3. **Bottom-Left / Achievements Corner (`<label for="view-achievements">`):** Glowing Warm Silver (`#E5E7EB`) — Label: `03 // ACHIEVEMENTS`
  4. **Bottom-Right / Personal Corner (`<label for="view-personal">`):** Glowing Rosso Corsa Red (`#DC0000`) — Label: `04 // PERSONAL & PASSIONS`

### 3.3 The Transition Mechanics (`:has()`)

When any corner node is clicked (e.g., `#view-tech:checked`):
1. **Tree Recedes in 3D:**
   ```css
   body:not(:has(#view-tree:checked)) .tree-rig {
     transform: translateZ(-260px) scale(0.82);
     opacity: 0.12;
     filter: blur(4px);
     pointer-events: none;
   }
   ```
2. **Global Theme Shift:** `body:has(#view-tech:checked)` smoothly transitions `--bg-page`, `--accent`, and background texture.
3. **Workspace Panel Opens:** The matching `<section class="branch-panel" id="panel-tech">` transitions from `opacity: 0; pointer-events: none; transform: translateY(24px) scale(0.98);` to `opacity: 1; pointer-events: auto; transform: translateY(0) scale(1);` with internal scrolling (`overflow-y: auto; height: 100vh;`).
4. **Return to Tree Control:** Every panel MUST include a pinned, sleek `<label for="view-tree" class="back-to-tree">← Return to 3D Tree</label>` button in the top-left header.

---

## 4. Detailed Workspace Views

### 4.1 Tech & Projects View (`#panel-tech` — Triggered by Glowing Blue Corner)

* **Global Theme Shift:** Deep terminal dark mode (`#06080C`) with a faint technical dot-grid (`rgba(56, 189, 248, 0.06)`).
* **Layout:** Clean, responsive CSS Grid (`repeat(auto-fit, minmax(340px, 1fr))`, `gap: 24px`) of **Terminal Project Cards**.
* **Anatomy of Every Terminal Project Card:**
  * **Surface:** Matte dark `#0D1117` with `1px solid rgba(56, 189, 248, 0.18)` border. On hover, border sharpens to `rgba(56, 189, 248, 0.6)` and card lifts subtly (`translateY(-4px)`).
  * **Terminal Title Bar:** Top bar (`border-bottom: 1px solid rgba(255, 255, 255, 0.06)`) with 3 muted window dots and a monospace path (e.g., `~/projects/smart-grid-iot.sh`) + blinking CSS cursor `_`.
  * **Project Body:** Clear project title, concise architectural description, and key impact/features.
  * **Tech Stack Row:** Clean monospace pill tags (e.g., `C++`, `ESP32`, `React`, `PostgreSQL`) styled with `#161B22` fill and `#38BDF8` text.
  * **Pinned Footer with GitHub Link:** A dedicated bottom bar (`margin-top: auto; border-top: 1px solid rgba(255, 255, 255, 0.06)`) containing a crisp **GitHub Repository link** (`<a href="..." target="_blank" rel="noopener">View Source on GitHub ↗</a>`) with an inline GitHub SVG icon.

### 4.2 IEEE & Volunteering View (`#panel-ieee`)

* **Global Theme Shift:** Deep IEEE Navy (`#061320`) with subtle geometric gridlines and IEEE Blue (`#00629B`) + IEEE Day Gold (`#F5A623`) accents.
* **Content:** Keep the IEEE diamond/kite geometric motifs, pulsing global node indicators, and native `<details>`/`<summary>` drawers for roles, events, and volunteering milestones—styled with crisp hairline borders instead of heavy gradients.

### 4.3 Achievements View (`#panel-achievements`)

* **Global Theme Shift:** Neutral Editorial mode—either refined Warm Alabaster (`#F4F3EF` with `#18181B` ink) OR Matte Slate (`#141416` with `#E5E7EB` ink).
* **Content:** Minimalist gallery cards with generous whitespace and native HTML **Popovers** (`popover` + `popovertarget`) for inspecting full certificate/award details.

### 4.4 Personal, Hobbies & Easter Eggs View (`#panel-personal`)

* **Global Theme Shift:** Matte Studio Charcoal (`#0E0D0F`) with subtle warm paper/canvas texture accents.
* **Preserve & Polish ALL Easter Eggs (No Clutter, High Craft):**
  * **Painting:** Framed mini artwork cards with realistic CSS matting (`box-shadow` layers) and subtle background brushstroke accents.
  * **F1 Passion:** Pure-CSS **5-red-lights start gantry** (lights up on hover), **Ferrari (`#DC0000`) / Red Bull (`#0600EF` / `#FFD700`)** telemetry toggle, and **3D Flip Badges** for `LH44`, `CL16`, and `MV33`.
  * **Football Clubs:** Subtle **FC Barcelona** (Blaugrana `#004D98` / `#A50044` with *"Més que un club"* hover tooltip) and **Club Africain** (Red & White `#E30613` / `#FFFFFF` diagonal stripe badge).
  * **Music 3D Vinyl Crate:** Clean grid of artist sleeves that slide out a spinning pure-CSS vinyl record on hover for **Tame Impala**, **KTYB**, **The Alchemist**, **Travis Scott / Cactus Jack**, **Kanye West**, and **Kendrick Lamar**.

### 4.5 Persistent Pure-HTML Spotify Dock

* Keep the fixed `<details class="spotify-dock">` in the bottom-right corner (`z-index: 9999`) so it remains accessible both on the 3D Tree Stage and inside every opened branch workspace.

---

## 5. Refactoring Milestones for `agy`

### Milestone 1: Strip Generic Styling & Build the 3D Tree Stage
* Delete the thin vertical line timeline layout and remove all generic neon/purple gradients.
* Implement the 5 hidden `<input type="radio">` state controllers and the full-viewport `#tree-stage` with the 3-layer `translateZ` volumetric tree and 4 glowing corner `<label>` nodes.
* **Verify:** Landing page is matte `#0A0C10`, tree has visible 3D depth, and only the 4 corner nodes glow.

### Milestone 2: Wire the `:has()` Theme-Shift & Tech Terminal Panel
* Implement the `:has(#view-tech:checked)` transition so clicking the glowing blue corner pushes the 3D tree back, shifts to `#06080C` dark mode, and opens `#panel-tech`.
* Build the grid of Terminal Project Cards with monospace headers, tech stack tags, and pinned **GitHub Repo links** at the bottom of every card, plus the `← Return to 3D Tree` button.
* **Verify:** Clicking the blue corner smoothly opens the terminal cards; clicking Back smoothly restores the 3D tree.

### Milestone 3: Wire IEEE, Achievements & Personal Panels
* Connect `#view-ieee`, `#view-achievements`, and `#view-personal` to their respective glowing corners with distinct global theme shifts and crisp hairline styling.
* Ensure all F1, Football, Painting, and Music 3D Vinyl easter eggs and native Popovers work cleanly inside their panels.

### Milestone 4: Responsive & Accessibility Polish
* Ensure the 3D tree scales cleanly on smaller viewports (mobile/tablet) without overlapping corner labels.
* Wrap 3D transitions in `@media (prefers-reduced-motion: no-preference)` and verify full keyboard navigation (`Tab` + `Space`/`Enter`) with zero JavaScript.