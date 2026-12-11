# Content Replacement Specification: Mohamed Rayen Said Portfolio (`CONTENT_UPDATE.md`)

## 1. Objective & Preservation Rules
Replace all placeholder text, cards, links, and metadata across the 5 HTML pages (`index.html`, `tech.html`, `ieee.html`, `achievements.html`, `personal.html`) with the real personal, technical, IEEE, and achievement data below.

**MANDATORY CONSTRAINTS:**
- **Keep 100% of existing visuals & mechanics intact:** Do NOT alter the 3D Kinetic Architectural Tree SVG, Cross-Document View Transitions (`@view-transition`), exploding 3D card animations, floating background SVG layers, custom theme scrollbars, Holographic Profile Card 3x3 `:has()` tilt matrix, sticky scroll fly-through, or pure-HTML `<details>` Spotify dock.
- **Zero JavaScript:** Maintain 0% JS across all files.
- **Privacy Rule:** Do NOT display any home street address or personal phone number anywhere on the site.
- **SEO & Identity Disambiguation:** On every page, update `<title>` and `<meta name="description">` to pair **Mohamed Rayen Said** with **ISIMM Monastir**, **Business Computing**, **IEEE IAS-PES (IA34/PE31)**, and **AMR Solutions (Agritech AIoT)** so search engines clearly distinguish this portfolio from homonyms and unrelated "AMR" acronyms.

---

## 2. Page 1: `index.html` (Hero Intro, Holographic Profile Card & 3D Tree)

### 2.1 Hero Intro Copy (Left Column)
- **Kicker Badge:** `// FULLSTACK · AI SYSTEMS · IEEE LEADER`
- **Headline:** `Mohamed Rayen Said`
- **Subtitle / Bio:**
  > 23-year-old Business Computing student at ISIMM (Monastir), AI & software builder, and 4-year IEEE volunteer. Building fullstack applications, multi-agent AI systems, offline-first Agritech AIoT, and high-trust technical communities.
- **Quick Metadata Pills:** `Monastir / Oudhref, Tunisia` · `Co-Founder, AMR Solutions` · `IEEE IAS-PES Advisor`
- **Scroll Prompt:** `Scroll to Enter the Living Tree ↓`

### 2.2 Holographic Profile Card (Right Column — React Bits Style)
- **Card Name:** `Mohamed Rayen Said`
- **Card Role:** `Business Computing · AI & Fullstack Builder`
- **Avatar Image Path:** `assets/avatar.png` *(keep a clean fallback monogram `MRS` if the image file is not yet present)*
- **Footer Handle:** `@rayen-said`
- **Status Indicator:** Pulsing green dot + `Open to Build`
- **Contact Button (`popovertarget="contact-popover"`):** Opens a native HTML `<div id="contact-popover" popover>` containing:
  - **GitHub:** `https://github.com/rayen-said`
  - **IEEE Collabratec:** `https://ieee-collabratec.ieee.org/app/p/MohamedrayenSaid956843`
  - **AMR Solutions:** `https://www.amrsolutions.tech`
  - **Email:** `mailto:[REPLACE_WITH_YOUR_EMAIL]`
  - **LinkedIn:** `[REPLACE_WITH_YOUR_LINKEDIN_URL]`

### 2.3 3D Kinetic Tree Section (`#tree`)
- Keep all 4 glowing interactive corner links pointing to:
  1. `tech.html` — `01 // PROJECTS & TECH` (`Fullstack, AI Agents & Systems`)
  2. `ieee.html` — `02 // IEEE & VOLUNTEERING` (`4-Year Journey · IA34/PE31 & C16`)
  3. `achievements.html` — `03 // ACHIEVEMENTS` (`Honors, Rankings & Milestones`)
  4. `personal.html` — `04 // PERSONAL & PASSIONS` (`F1, Football, Art & Vinyl Crate`)

---

## 3. Page 2: `tech.html` (01 // Projects & Tech — GitHub Dark Universe)

### 3.1 Section Header
- **Title:** `01 // PROJECTS & TECH`
- **Subtitle:** `Fullstack platforms, multi-agent AI architectures, quantized edge vision, and low-level systems engineering.`
- **Technical Interests Strip (Compact Monospace Tags):** `AI Systems & Agents` · `Fullstack Web` · `IoT & Edge AI` · `ADAS & Smart Transportation` · `Automation` · `Cloud Computing` · `C / C#` · `Python` · `TypeScript`

### 3.2 Terminal Project Cards (5 Cards — Exact Content)
*Note: Do NOT include any LoRa-to-MQTT gateway card.*

#### Card 1: AMR Solutions
- **Terminal Path:** `~/projects/amr-solutions`
- **Badge:** `ENTREPRENEURIAL ESSAI // AIoT`
- **Title:** `AMR Solutions — Smart Irrigation Platform`
- **Description:** `Entrepreneurial essai in precision agriculture: an offline-first AIoT smart irrigation platform engineered for resilient, automated farm management. Combines edge hardware telemetry with a fullstack web platform designed for low-connectivity environments.`
- **Tech Stack:** `Next.js` · `TypeScript` · `PostgreSQL` · `MQTT` · `ESP32-S3` · `Edge AI`
- **Footer Link:** `Visit AMR Solutions ↗` -> `https://www.amrsolutions.tech`

#### Card 2: 6G Smart Factory Multi-Agent System
- **Terminal Path:** `~/projects/ias-technical-challenge`
- **Badge:** `MULTI-AGENT // 6G`
- **Title:** `5-Agent Predictive Maintenance & 6G Smart Factory`
- **Description:** `Distributed five-agent industrial intelligence architecture built for the TSYP 13 IEEE IAS Technical Challenge. Orchestrates real-time PPE detection, cyber threat detection, remaining useful life (RUL) prediction, workplace hazard detection, and energy optimization over a unified MQTT messaging backbone.`
- **Tech Stack:** `Python` · `FastAPI` · `Next.js` · `MQTT` · `Multi-Agent AI`
- **Footer Link:** `View Source on GitHub ↗` -> `https://github.com/tsyp13utopiar843/IAS-Technical-Challenge`

#### Card 3: Edge Vision Deterrent System
- **Terminal Path:** `~/projects/yolov8n-edge-vision`
- **Badge:** `EDGE AI // ROBOTICS`
- **Title:** `Quantized YOLOv8n Robotic Deterrent`
- **Description:** `Custom-trained and quantized computer vision pipeline achieving 0.942 mAP50 for real-time pigeon detection, deployed directly onto a Raspberry Pi 4 autonomous robotic deterrent unit for low-latency edge inference.`
- **Tech Stack:** `Python` · `YOLOv8n` · `Model Quantization` · `Raspberry Pi 4` · `Computer Vision`
- **Footer Link:** `View Source on GitHub ↗` -> `https://github.com/rayen-said?tab=repositories` *(comment: `<!-- REPLACE_WITH_EXACT_REPO_URL -->`)*

#### Card 4: Raw C Web & WebSocket Server
- **Terminal Path:** `~/projects/c-http-ws-server`
- **Badge:** `SYSTEMS // NETWORKING`
- **Title:** `Dual-Mode HTTP & WebSocket Server`
- **Description:** `High-performance, zero-dependency server built completely from scratch in C. Handles raw POSIX socket connections, HTTP/1.1 request parsing, and stateful WebSocket protocol upgrades for real-time bidirectional communication.`
- **Tech Stack:** `C` · `POSIX Sockets` · `HTTP/1.1` · `WebSockets` · `Systems Programming`
- **Footer Link:** `View Source on GitHub ↗` -> `https://github.com/rayen-said?tab=repositories` *(comment: `<!-- REPLACE_WITH_EXACT_REPO_URL -->`)*

#### Card 5: IEEE IAS-PES ISIMM Joint Chapter Portal
- **Terminal Path:** `~/projects/ias-pes-isimm-web`
- **Badge:** `COMMUNITY // COLLABORATOR`
- **Title:** `IEEE IAS-PES ISIMM Joint Chapter Website`
- **Description:** `Collaborator on the official web portal for the IEEE Industry Applications & Power & Energy Society ISIMM Student Branch Joint Chapter—showcasing technical workshops, industry visits, chapter magazines, engineering resources, and community updates.`
- **Tech Stack:** `Next.js` · `React` · `Tailwind CSS` · `Community Hub`
- **Footer Links (Dual):**
  - `Live Portal ↗` -> `https://ias-pes-isimm.ieee.tn/`
  - `GitHub Repo ↗` -> `https://github.com/HamzaHajMtir1/IAS-PES-ISIMM-Joint-Chapter-Website`

---

## 4. Page 3: `ieee.html` (02 // IEEE & Volunteering — IEEE Blue Universe)

### 4.1 Section Header & Verification Bar
- **Title:** `02 // IEEE & VOLUNTEERING`
- **Subtitle:** `4 Years of IEEE Membership · IEEE Tunisia Section · IEEE Region 8 · Building high-trust technical communities at ISIMM (Monastir).`
- **Verification Links:**
  - `IEEE Collabratec Profile ↗` -> `https://ieee-collabratec.ieee.org/app/p/MohamedrayenSaid956843`
  - `IEEE PES Global Chapter Locator ↗` -> `https://ieee-pes.org/membership-overview/chapter-locator/`
  - `IAS-PES ISIMM Portal ↗` -> `https://ias-pes-isimm.ieee.tn/`

### 4.2 Leadership Timeline (Native `<details>`/`<summary>` Drawers — Reverse Chronological)

1. **Advisor — IEEE IAS/PES ISIMM Student Branch Joint Chapter (`IA34/PE31`)**
   - **Term:** `Jan 2026 – Dec 2026` · **Badge:** `CURRENT ROLE`
   - **Details:** Advising the 2026 executive committee on chapter strategy, governance, and technical programming continuity. Under this advisory mandate, the joint chapter earned the **IEEE Tunisia Section SAC Chapter Comeback – The Spotlight Series Award**.
2. **Chair — IEEE IAS/PES ISIMM Student Branch Joint Chapter (`IA34/PE31`)**
   - **Term:** `Mar 2024 – Dec 2025` · **Badge:** `FOUNDING / EARLY CHAIR`
   - **Details:** Led the joint chapter from its 2024 launch at ISIMM, uniting IEEE Industry Applications (IAS) and Power & Energy (PES) initiatives through workshops, industry engagement, and community growth. Listed as primary officer in the global IEEE PES Chapter Locator (`Monastir, IA34/PE31, R8`). Guided the chapter to win the **2024 IEEE PES High Performing Student Branch Chapter (HPSBC) Award**.
3. **Treasurer — IEEE ISIMM Student Branch**
   - **Term:** `Sep 2023 – Dec 2024` · **Badge:** `EXECUTIVE COMMITTEE`
   - **Details:** Managed student branch treasury, event budgeting, and financial transparency supporting multi-society technical workshops, hackathons, and student conferences across ISIMM.
4. **Treasurer — IEEE Computer Society ISIMM Student Branch Chapter (`C16`)**
   - **Term:** `Jan 2023 – Jan 2024` · **Badge:** `CHAPTER OFFICER`
   - **Details:** Handled chapter financial operations and supported hands-on software engineering bootcamps, competitive programming prep, and developer community events.

### 4.3 Community Speaking & Advocacy Card
- **Title:** `Speaker & Mentor — IEEE Opportunities Sessions`
- **Description:** `Conducted multiple live sessions guiding engineering and computing students through the IEEE ecosystem—covering technical societies, global competitions, volunteer leadership paths, professional networking, and funding opportunities.`

### 4.4 IEEE Societies, Councils & Communities Card (From Official Collabratec Roster)
Display as clean categorized badge clusters:
- **Technical Societies (8):** `IAS (Industry Applications)` · `PES (Power & Energy)` · `Computer Society (CS)` · `ComSoc` · `IES (Industrial Electronics)` · `VTS (Vehicular Technology)` · `EMBS` · `Education Society`
- **Technical Councils (5):** `Sensors Council` · `Systems Council` · `Nanotechnology Council` · `Transportation Electrification Council` · `Council on Superconductivity`
- **Affinity Groups & Networks (4):** `IEEE Young Professionals` · `Women in Engineering (WIE)` · `IEEE SIGHT` · `IEEE Consultants Network`
- **Specialized Communities:** `Future Networks` · `Smart Cities` · `Entrepreneurship` · `Pre-University STEM` · `PES Women in Power Enlightenment` · `CS Cloud Computing` · `CS Computer Architecture` · `CS Microprocessors & Microcomputers` · `CS Microprogramming & Microarchitecture` · `CS Visualization & Graphics` · `EMBS Bionanotechnology & BioMEMS`

---

## 5. Page 4: `achievements.html` (03 // Achievements — White & Gold Universe)

Build **6 Museum-Plaque Cards**, each paired with a native HTML `popover` modal (`popovertarget="achieve-modal-N"`) displaying full context and verification links:

1. **Class First Rank (1st Place) — Academic Excellence**
   - **Date / Tag:** `2025` · `ACADEMIC HONOR`
   - **Summary:** Ranked **1st in class** in Business Computing at the Higher Institute of Informatics & Mathematics of Monastir (ISIMM).
   - **Popover Detail:** Recognized for top academic standing while concurrently leading IEEE chapter operations and engineering fullstack & AIoT systems.
2. **AMR Solutions — Entrepreneurial Essai (Agritech AIoT)**
   - **Date / Tag:** `ENTREPRENEURIAL ESSAI` · `AGRITECH`
   - **Summary:** Co-founded **AMR Solutions**, an entrepreneurial venture building an offline-first AIoT smart irrigation platform for precision agriculture.
   - **Popover Detail:** Hands-on founder experience taking a hardware-plus-software Agritech concept from architecture and edge telemetry to a fullstack product (`amrsolutions.tech`), navigating real-world product design, operations, and startup building.
3. **IEEE PES High Performing Student Branch Chapter (HPSBC) Award**
   - **Date / Tag:** `2024` · `GLOBAL IEEE SOCIETY AWARD`
   - **Summary:** Society-level IEEE Power & Energy Society distinction earned by **IEEE IAS/PES ISIMM SBJC** during Mohamed Rayen Said's mandate as **Chapter Chair**.
   - **Popover Detail:** Celebrates high-impact student chapter programming, technical events, and member growth under the IEEE PES Students & Young Professionals program (`#IEEEPESSYP`). Link: `https://ias-pes-isimm.ieee.tn/about`.
4. **IEEE Tunisia Section SAC — Chapter Comeback (The Spotlight Series) Award**
   - **Date / Tag:** `2026` · `NATIONAL IEEE SECTION AWARD`
   - **Summary:** Awarded to **IEEE IAS/PES ISIMM SBJC** by the IEEE Tunisia Section Student Activities Committee during his tenure as **Chapter Advisor**.
   - **Popover Detail:** National Student Activities Committee (`#IEEETunisiaSAC`) recognition highlighting the joint chapter's sustained momentum, revival, and excellence across Tunisia. Link: `https://ias-pes-isimm.ieee.tn/about`.
5. **2nd Place — All Night Challenge**
   - **Date / Tag:** `HACKATHON` · `RUNNER-UP`
   - **Summary:** Secured **2nd Place** in the intensive overnight All Night Challenge engineering & problem-solving competition.
   - **Popover Detail:** Delivered a complete, high-pressure technical solution under strict overnight hackathon deadlines.
6. **IEEEXtreme 19.0 Global Programming Competition**
   - **Date / Tag:** `October 2025` · `COMPETITIVE PROGRAMMING`
   - **Summary:** Multi-edition IEEEXtreme competitor achieving a personal best of **961 points** and **Global Rank #2,039** among **8,179 registered teams** (**18,565+ participants** worldwide).
   - **Popover Detail:** Competed across multiple 24-hour global algorithmic programming editions, culminating in a personal-best 961-point performance during IEEEXtreme 19.0.

---

## 6. Page 5: `personal.html` (04 // Personal & Passions — Sporty/Artsy Red Universe)

### 6.1 Section Header & Marking Points
- **Title:** `04 // PERSONAL & PASSIONS`
- **Subtitle:** `Beyond the terminal—motorsports telemetry, football loyalty, canvas brushstrokes, and the soundtrack behind every build.`
- **Key Marking Points Strip:**
  - `Roots` — Raised in **Oudhref, Gabes (Tunisia)**; grounding curiosity and resilience.
  - `Campus` — **Business Computing at ISIMM (Monastir)**, combining engineering depth with product thinking.
  - `Community` — **4 years in IEEE**, growing from Computer Society Treasurer to IAS-PES Chair & Advisor.
  - `Venture` — Co-founding **AMR Solutions**, an entrepreneurial essai in offline-first Agritech AIoT.

### 6.2 Formula 1 Telemetry & Driver Grid
- **5-Red-Lights Start Gantry:** Keep the pure-CSS hover start-light sequence (`Lights out and away we go`).
- **Pit Wall Livery Toggle (Pure-CSS Radio Toggle):** Switch seamlessly between **Scuderia Ferrari** (`#DC0000` / `#FFF200`) and **Oracle Red Bull Racing** (`#0600EF` / `#FF1801` / `#FFD700`) telemetry accents.
- **3D Flip Driver Badges:**
  - `LH44` — Front: `44` | Back: `Lewis Hamilton · Still We Rise · Relentless pace & mastery.`
  - `CL16` — Front: `16` | Back: `Charles Leclerc · Scuderia Ferrari · Pure qualifying speed.`
  - `MV33` — Front: `33` | Back: `Max Verstappen · Relentless precision · Lap after lap.`

### 6.3 Football Club Easter Eggs
- **FC Barcelona:** Blaugrana (`#004D98` & `#A50044`) interactive badge/ribbon with hover reveal: *"Més que un club"*.
- **Club Africain:** Crisp Red & White (`#E30613` & `#FFFFFF`) diagonal-stripe badge/ribbon celebrating Tunisia's iconic club.

### 6.4 Painting Mini-Gallery
- Matted CSS picture-frame cards (`box-shadow` gallery matting) with ready-to-swap image slots (`assets/painting-1.jpg`, `assets/painting-2.jpg`, `assets/painting-3.jpg`) and clean fallback canvas art textures + captions (`Canvas Studies`, `Color & Contrast`, `Studio Sketches`).

### 6.5 3D Vinyl Crate (Slide-Out Spinning Records)
Ensure all **6 artist sleeves** are present with distinct visual themes and slide-out spinning vinyl records on hover:
1. **Tame Impala** — Iridescent flowing *Currents*-inspired wave gradient sleeve (`Psychedelic Synth / Late-Night Coding`).
2. **KTYB** — High-contrast Tunisian underground hip-hop aesthetic (`Tunisian Hip-Hop / Raw Lyricism`).
3. **The Alchemist** — Gritty vintage 45rpm sample-digging label aesthetic (`Master Production / Crate Digging`).
4. **Travis Scott / Cactus Jack** — Earthy desert brown/olive distressed Cactus Jack aesthetic (`High-Energy / Atmospheric Trap`).
5. **Kanye West** — Minimalist high-fashion album-era color block (`Boundary-Pushing Production`).
6. **Kendrick Lamar** — Sharp editorial monochrome & crimson typography sleeve (`Storytelling / Precision Craft`).

---

## 7. Global Pure-HTML Spotify Playlist Dock (All 5 Pages)
- Keep the fixed `<details class="spotify-dock">` on `index.html`, `tech.html`, `ieee.html`, `achievements.html`, and `personal.html`.
- Ensure the `<iframe>` src is clearly marked with `<!-- REPLACE_WITH_YOUR_SPOTIFY_PLAYLIST_EMBED_URL -->` so the owner can paste their exact Spotify playlist embed link once.

---
