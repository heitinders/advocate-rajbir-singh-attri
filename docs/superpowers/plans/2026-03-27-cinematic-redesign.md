# Cinematic Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Redesign the Advocate Rajbir Singh Attri single-page website from a generic template feel into a cinematic 6-scene scroll experience with unique compositions per scene, mobile-first.

**Architecture:** Single HTML file rewrite. Same fonts, colors, and content. CSS keyframes for hero reveal, IntersectionObserver for scroll-triggered animations, native scroll-snap for mobile galleries. ~50 lines vanilla JS, zero dependencies.

**Tech Stack:** HTML5, CSS3 (keyframes, scroll-snap, @property, clip-path, mask-image, sticky), vanilla JavaScript (IntersectionObserver, requestAnimationFrame)

**Spec:** `docs/superpowers/specs/2026-03-27-cinematic-redesign-design.md`

---

## File Structure

This is a single-file project. All changes happen in `index.html`. The plan is structured as sequential tasks that progressively replace sections of the file.

- **Modify:** `index.html` — the entire site (CSS + HTML + JS)

Since this is a full rewrite of one file with significant structural changes, we'll build it as a new file and replace the original at the end. This avoids partial states where the site is half-old, half-new.

- **Create:** `index-v2.html` — the redesigned site (built incrementally)
- **Backup:** `index-v1-backup.html` — copy of the current site before replacement

No test files — this is a static HTML site. Verification is visual (open in browser). Each task ends with "open in browser and verify."

---

### Task 1: Scaffold and CSS Variables

**Files:**
- Create: `index-v2.html`

Set up the HTML skeleton, head, fonts (with preconnect), CSS reset, CSS variables, and the empty body structure with all 6 scene containers.

- [ ] **Step 1: Create the scaffold file**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Advocate Rajbir Singh Attri | Senior Legal Practitioner & Constitutional Counsel</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;500;600;700;800;900&family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&family=Playfair+Display:ital,wght@0,400;0,500;0,600;0,700;0,800;0,900;1,400&display=swap" rel="stylesheet">
    <style>
        :root {
            --gold: #C9A84C;
            --gold-light: #E8D48B;
            --gold-dark: #8B6914;
            --navy: #0A1628;
            --navy-light: #1A2A4A;
            --navy-mid: #0F1D35;
            --cream: #F5F0E8;
            --white: #FFFFFF;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }

        body {
            font-family: 'Cormorant Garamond', Georgia, serif;
            background: var(--navy);
            color: var(--cream);
            overflow-x: hidden;
        }

        /* Reduced motion: skip all animations, show final state */
        @media (prefers-reduced-motion: reduce) {
            *, *::before, *::after {
                animation: none !important;
                transition: none !important;
            }
            [data-animate] {
                opacity: 1 !important;
                clip-path: none !important;
                transform: none !important;
            }
        }
    </style>
</head>
<body>
    <!-- Scene 1: Cold Open -->
    <section class="scene scene-hero" id="hero"></section>

    <!-- Scene 2: The Advocate -->
    <section class="scene scene-advocate" id="about"></section>

    <!-- Scene 3: The Record -->
    <section class="scene scene-record" id="record"></section>

    <!-- Scene 4: The Arena -->
    <section class="scene scene-arena" id="arena"></section>

    <!-- Scene 5: The Impact -->
    <section class="scene scene-impact" id="impact"></section>

    <!-- Scene 6: The Vision -->
    <section class="scene scene-vision" id="vision"></section>
</body>
</html>
```

- [ ] **Step 2: Open in browser, verify blank dark page loads with no errors**

Run: Open `index-v2.html` in browser, check console for errors.
Expected: Dark navy page, no errors, fonts loading.

- [ ] **Step 3: Commit**

```bash
cp index.html index-v1-backup.html
git add index-v2.html index-v1-backup.html
git commit -m "feat: scaffold cinematic redesign with CSS variables and scene containers"
```

---

### Task 2: Navigation (Mobile-First)

**Files:**
- Modify: `index-v2.html` — add nav CSS and HTML

Build the fixed nav with mobile menu overlay and scene counter. This is the broken feature in the current site (hamburger does nothing), so it's important to get right early.

- [ ] **Step 1: Add navigation CSS to the `<style>` block**

Add after the reduced-motion block:

```css
/* ===== NAVIGATION ===== */
nav {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    z-index: 1000;
    padding: 16px 24px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    transition: background 0.4s ease, padding 0.4s ease;
    background: transparent;
}

nav.scrolled {
    background: rgba(10, 22, 40, 0.95);
    backdrop-filter: blur(20px);
    padding: 12px 24px;
    border-bottom: 1px solid rgba(201, 168, 76, 0.2);
}

.nav-logo {
    font-family: 'Cinzel', serif;
    font-size: 18px;
    font-weight: 700;
    color: var(--gold);
    letter-spacing: 3px;
    text-decoration: none;
}

.nav-right {
    display: flex;
    align-items: center;
    gap: 16px;
}

.scene-counter {
    font-family: 'Cinzel', serif;
    font-size: 10px;
    letter-spacing: 2px;
    color: rgba(245, 240, 232, 0.4);
    text-transform: uppercase;
}

.nav-links {
    display: none;
    list-style: none;
    gap: 40px;
}

.nav-links a {
    font-family: 'Cinzel', serif;
    font-size: 12px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--cream);
    text-decoration: none;
    position: relative;
    transition: color 0.3s;
}

.nav-links a::after {
    content: '';
    position: absolute;
    bottom: -4px;
    left: 0;
    width: 0;
    height: 1px;
    background: var(--gold);
    transition: width 0.3s ease;
}

.nav-links a:hover { color: var(--gold); }
.nav-links a:hover::after { width: 100%; }

/* Mobile menu button */
.menu-btn {
    width: 32px;
    height: 32px;
    border: 1px solid rgba(201, 168, 76, 0.4);
    background: none;
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 4px;
    border-radius: 2px;
    transition: border-color 0.3s;
}

.menu-btn:hover { border-color: var(--gold); }

.menu-btn span {
    display: block;
    width: 14px;
    height: 1px;
    background: var(--gold);
    transition: all 0.3s;
}

/* Full-screen mobile overlay */
.nav-overlay {
    position: fixed;
    inset: 0;
    z-index: 1001;
    background: rgba(10, 22, 40, 0.98);
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    visibility: hidden;
    transition: opacity 0.4s ease, visibility 0.4s ease;
}

.nav-overlay.open {
    opacity: 1;
    visibility: visible;
}

.nav-overlay-links {
    list-style: none;
    text-align: center;
    display: flex;
    flex-direction: column;
    gap: 32px;
}

.nav-overlay-links a {
    font-family: 'Cinzel', serif;
    font-size: 20px;
    letter-spacing: 6px;
    text-transform: uppercase;
    color: var(--cream);
    text-decoration: none;
    transition: color 0.3s;
}

.nav-overlay-links a:hover,
.nav-overlay-links a.active { color: var(--gold); }

.nav-overlay-close {
    position: absolute;
    top: 20px;
    right: 24px;
    background: none;
    border: none;
    color: var(--gold);
    font-size: 28px;
    cursor: pointer;
    font-family: 'Cinzel', serif;
}

/* Desktop: show inline links, hide menu button and counter */
@media (min-width: 769px) {
    nav { padding: 20px 60px; }
    nav.scrolled { padding: 12px 60px; }
    .nav-links { display: flex; }
    .menu-btn { display: none; }
    .scene-counter { display: none; }
}
```

- [ ] **Step 2: Add navigation HTML inside `<body>`, before Scene 1**

```html
<!-- NAVIGATION -->
<nav id="navbar">
    <a href="#hero" class="nav-logo">RSA</a>
    <ul class="nav-links">
        <li><a href="#about">About</a></li>
        <li><a href="#record">Record</a></li>
        <li><a href="#arena">Arena</a></li>
        <li><a href="#impact">Impact</a></li>
        <li><a href="#vision">Vision</a></li>
    </ul>
    <div class="nav-right">
        <span class="scene-counter" id="sceneCounter">1 / 6</span>
        <button class="menu-btn" id="menuBtn" aria-label="Open menu" aria-expanded="false">
            <span></span><span></span>
        </button>
    </div>
</nav>

<!-- MOBILE MENU OVERLAY -->
<div class="nav-overlay" id="navOverlay">
    <button class="nav-overlay-close" id="menuClose" aria-label="Close menu">&times;</button>
    <ul class="nav-overlay-links">
        <li><a href="#about" class="overlay-link">About</a></li>
        <li><a href="#record" class="overlay-link">Record</a></li>
        <li><a href="#arena" class="overlay-link">Arena</a></li>
        <li><a href="#impact" class="overlay-link">Impact</a></li>
        <li><a href="#vision" class="overlay-link">Vision</a></li>
    </ul>
</div>
```

- [ ] **Step 3: Open in browser at mobile width (375px), verify nav renders with RSA logo, counter "1/6", and menu button. Tap menu button — nothing happens yet (JS not added). Resize to desktop — verify inline links appear, button hidden.**

- [ ] **Step 4: Commit**

```bash
git add index-v2.html
git commit -m "feat: add mobile-first navigation with overlay and scene counter"
```

---

### Task 3: Scene 1 — Cold Open (Hero)

**Files:**
- Modify: `index-v2.html` — add hero CSS and HTML

The most critical scene. Layered reveal sequence: darkness → court silhouette → scales emblem → name (clip-path wipe) → credentials cascade.

- [ ] **Step 1: Add hero CSS to the `<style>` block**

```css
/* ===== SCENE 1: COLD OPEN ===== */
.scene-hero {
    position: relative;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    background: #000;
}

.hero-bg {
    position: absolute;
    inset: 0;
    background:
        radial-gradient(ellipse at center, rgba(10, 22, 40, 0.4) 0%, rgba(0, 0, 0, 0.8) 70%),
        url('https://upload.wikimedia.org/wikipedia/commons/thumb/4/4c/Supreme_Court_of_India_-_Central_Wing.jpg/1280px-Supreme_Court_of_India_-_Central_Wing.jpg') center 30%/cover no-repeat;
    filter: saturate(0.3) brightness(0.4);
    opacity: 0;
    animation: heroRevealBg 2s ease 0.5s forwards;
}

@keyframes heroRevealBg {
    to { opacity: 0.15; }
}

.hero-content {
    position: relative;
    z-index: 2;
    text-align: center;
    max-width: 900px;
    padding: 0 24px;
}

/* Emblem: circle draws in, then scales icon fades */
.hero-emblem {
    width: 80px;
    height: 80px;
    margin: 0 auto 32px;
    position: relative;
    opacity: 0;
    animation: fadeIn 0.6s ease 1.5s forwards;
}

.hero-emblem svg {
    width: 100%;
    height: 100%;
}

.hero-emblem-circle {
    fill: none;
    stroke: var(--gold);
    stroke-width: 2;
    stroke-dasharray: 239;
    stroke-dashoffset: 239;
    animation: drawCircle 0.7s ease 1.5s forwards;
}

@keyframes drawCircle {
    to { stroke-dashoffset: 0; }
}

.hero-emblem-icon {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 32px;
    filter: grayscale(0.5);
    opacity: 0;
    animation: fadeIn 0.4s ease 2.0s forwards;
}

/* Label and name */
.hero-label {
    font-family: 'Cinzel', serif;
    font-size: 11px;
    letter-spacing: 6px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 12px;
    opacity: 0;
    animation: fadeIn 0.6s ease 2.2s forwards;
}

.hero-advocate {
    font-family: 'Cinzel', serif;
    font-size: clamp(16px, 2vw, 20px);
    color: var(--white);
    letter-spacing: 4px;
    margin-bottom: 4px;
    opacity: 0;
    animation: fadeIn 0.5s ease 2.4s forwards;
}

.hero-name {
    font-family: 'Cinzel', serif;
    font-size: clamp(32px, 8vw, 72px);
    font-weight: 800;
    line-height: 1.1;
    margin-bottom: 20px;
    background: linear-gradient(135deg, var(--gold-light), var(--gold), var(--gold-dark));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    clip-path: inset(0 100% 0 0);
    animation: clipReveal 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94) 2.6s forwards;
}

@keyframes clipReveal {
    to { clip-path: inset(0 0 0 0); }
}

.hero-designation {
    font-family: 'Cinzel', serif;
    font-size: clamp(10px, 1.5vw, 14px);
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--gold-light);
    margin-bottom: 24px;
    opacity: 0;
    animation: fadeIn 0.6s ease 3.2s forwards;
}

.hero-tagline {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(16px, 2vw, 22px);
    font-style: italic;
    color: rgba(245, 240, 232, 0.6);
    max-width: 560px;
    margin: 0 auto 28px;
    line-height: 1.6;
    opacity: 0;
    animation: fadeIn 0.6s ease 3.5s forwards;
}

.hero-badges {
    display: flex;
    justify-content: center;
    gap: 12px;
    flex-wrap: wrap;
}

.hero-badge {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 6px 14px;
    border: 1px solid rgba(201, 168, 76, 0.3);
    border-radius: 2px;
    font-family: 'Cinzel', serif;
    font-size: 10px;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: rgba(201, 168, 76, 0.7);
    background: rgba(201, 168, 76, 0.03);
    opacity: 0;
}

.hero-badge:nth-child(1) { animation: fadeSlideUp 0.5s ease 3.7s forwards; }
.hero-badge:nth-child(2) { animation: fadeSlideUp 0.5s ease 3.8s forwards; }
.hero-badge:nth-child(3) { animation: fadeSlideUp 0.5s ease 3.9s forwards; }

.hero-badge-dot {
    width: 5px;
    height: 5px;
    background: var(--gold);
    border-radius: 50%;
}

/* Scroll indicator */
.scroll-indicator {
    position: absolute;
    bottom: 32px;
    left: 50%;
    transform: translateX(-50%);
    opacity: 0;
    animation: fadeIn 0.6s ease 4.2s forwards;
}

.scroll-line {
    width: 1px;
    height: 40px;
    background: linear-gradient(to bottom, var(--gold), transparent);
    animation: scrollPulse 2s ease-in-out infinite 4.2s;
}

@keyframes scrollPulse {
    0%, 100% { opacity: 1; transform: scaleY(1); }
    50% { opacity: 0.3; transform: scaleY(0.5); }
}

@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

@keyframes fadeSlideUp {
    from { opacity: 0; transform: translateY(12px); }
    to { opacity: 1; transform: translateY(0); }
}
```

- [ ] **Step 2: Replace Scene 1 HTML placeholder**

```html
<!-- Scene 1: Cold Open -->
<section class="scene scene-hero" id="hero">
    <div class="hero-bg"></div>
    <div class="hero-content">
        <div class="hero-emblem">
            <svg viewBox="0 0 80 80">
                <circle class="hero-emblem-circle" cx="40" cy="40" r="38"/>
            </svg>
            <div class="hero-emblem-icon">&#9878;</div>
        </div>
        <div class="hero-label">Senior Legal Practitioner</div>
        <div class="hero-advocate">Advocate</div>
        <h1 class="hero-name">Rajbir Singh Attri</h1>
        <div class="hero-designation">Constitutional & Government Counsel &bull; Social Leader &bull; Sportsperson</div>
        <p class="hero-tagline">
            Championing justice with unwavering conviction across India's highest courts for over fifteen years
        </p>
        <div class="hero-badges">
            <div class="hero-badge">
                <span class="hero-badge-dot"></span>
                Supreme Court of India
            </div>
            <div class="hero-badge">
                <span class="hero-badge-dot"></span>
                Punjab & Haryana High Court
            </div>
            <div class="hero-badge">
                <span class="hero-badge-dot"></span>
                HP High Court Bar Association
            </div>
        </div>
    </div>
    <div class="scroll-indicator">
        <div class="scroll-line"></div>
    </div>
</section>
```

- [ ] **Step 3: Open in browser, verify the full reveal sequence plays: darkness → background fades in → circle draws → scales appear → label → "Advocate" → name wipes in → designation → tagline → badges cascade → scroll line pulses. Check mobile (375px) and desktop (1440px).**

- [ ] **Step 4: Commit**

```bash
git add index-v2.html
git commit -m "feat: implement Scene 1 Cold Open with layered reveal sequence"
```

---

### Task 4: Scene 2 — The Advocate (Profile + About)

**Files:**
- Modify: `index-v2.html` — add Scene 2 CSS and HTML

Asymmetric 40/60 layout. Mobile: sticky photo with text sliding over it.

- [ ] **Step 1: Add Scene 2 CSS**

```css
/* ===== SCENE 2: THE ADVOCATE ===== */
.scene-advocate {
    position: relative;
    background: linear-gradient(180deg, var(--navy) 0%, var(--navy-mid) 100%);
}

.advocate-grid {
    display: grid;
    grid-template-columns: 1fr;
    max-width: 1200px;
    margin: 0 auto;
}

/* Mobile: sticky photo with text overlay */
.advocate-photo-wrap {
    position: sticky;
    top: 0;
    z-index: 1;
    height: 100vh;
}

.advocate-photo-frame {
    width: 100%;
    height: 100%;
    background: linear-gradient(135deg, var(--navy-light), var(--navy-mid));
    border: none;
    position: relative;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
}

.advocate-photo-frame img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.advocate-placeholder {
    text-align: center;
    color: rgba(201, 168, 76, 0.3);
}

.advocate-placeholder .placeholder-icon {
    font-size: 64px;
    margin-bottom: 12px;
    opacity: 0.5;
}

.advocate-placeholder p {
    font-family: 'Cinzel', serif;
    font-size: 11px;
    letter-spacing: 3px;
    text-transform: uppercase;
}

.advocate-photo-label {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    padding: 60px 24px 24px;
    background: linear-gradient(transparent, rgba(10, 22, 40, 0.9));
    z-index: 2;
}

.advocate-photo-label span {
    font-family: 'Cinzel', serif;
    font-size: 10px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--gold);
}

.advocate-corner {
    position: absolute;
    width: 24px;
    height: 24px;
    border: 2px solid var(--gold);
    z-index: 3;
}

.advocate-corner.tl { top: 16px; left: 16px; border-right: none; border-bottom: none; }
.advocate-corner.br { bottom: 80px; right: 16px; border-left: none; border-top: none; }

.advocate-text {
    position: relative;
    z-index: 2;
    margin-top: -33vh;
    padding: 40px 24px 80px;
    -webkit-mask-image: linear-gradient(to bottom, transparent 0%, black 15%);
    mask-image: linear-gradient(to bottom, transparent 0%, black 15%);
    background: linear-gradient(to bottom, transparent, var(--navy-mid) 15%);
}

.advocate-text .scene-label {
    font-family: 'Cinzel', serif;
    font-size: 11px;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 14px;
}

.advocate-text h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(26px, 4vw, 42px);
    color: var(--white);
    margin-bottom: 16px;
    line-height: 1.2;
}

.advocate-text .accent-line {
    width: 40px;
    height: 2px;
    background: linear-gradient(90deg, var(--gold), transparent);
    margin-bottom: 20px;
}

.advocate-text p {
    font-size: 18px;
    line-height: 1.8;
    color: rgba(245, 240, 232, 0.75);
    margin-bottom: 20px;
}

.advocate-text p:first-of-type::first-letter {
    font-family: 'Cinzel', serif;
    font-size: 52px;
    float: left;
    line-height: 1;
    margin-right: 10px;
    margin-top: 4px;
    color: var(--gold);
    font-weight: 700;
}

/* Desktop: side-by-side 40/60 */
@media (min-width: 769px) {
    .advocate-grid {
        grid-template-columns: 2fr 3fr;
        gap: 60px;
        padding: 100px 60px;
        align-items: start;
    }

    .advocate-photo-wrap {
        position: sticky;
        top: 100px;
        height: auto;
    }

    .advocate-photo-frame {
        aspect-ratio: 3/4;
        height: auto;
        border: 1px solid rgba(201, 168, 76, 0.2);
    }

    .advocate-text {
        margin-top: 0;
        padding: 0;
        -webkit-mask-image: none;
        mask-image: none;
        background: none;
    }
}
```

- [ ] **Step 2: Replace Scene 2 HTML placeholder**

```html
<!-- Scene 2: The Advocate -->
<section class="scene scene-advocate" id="about">
    <div class="advocate-grid">
        <div class="advocate-photo-wrap">
            <div class="advocate-photo-frame">
                <div class="advocate-placeholder">
                    <div class="placeholder-icon">&#128100;</div>
                    <p>Profile Portrait</p>
                    <p style="font-size:9px; margin-top:6px; letter-spacing:2px;">Replace with image</p>
                </div>
                <div class="advocate-corner tl"></div>
                <div class="advocate-corner br"></div>
            </div>
            <div class="advocate-photo-label">
                <span>Advocate &bull; Counsellor &bull; Leader</span>
            </div>
        </div>
        <div class="advocate-text" data-animate>
            <div class="scene-label">The Advocate</div>
            <h2>A Formidable Presence in India's Corridors of Justice</h2>
            <div class="accent-line"></div>
            <p>
                Advocate Rajbir Singh Attri stands among the most accomplished legal professionals practising before the superior courts of India. With a distinguished career spanning over fifteen years, he has carved an indelible mark across the domains of constitutional law, civil and criminal litigation, service law, and governmental advocacy. His legal journey, commencing in 2009, has been characterised by an extraordinary depth of knowledge, strategic brilliance, and an unshakeable commitment to the principles enshrined in the Constitution of India.
            </p>
            <p>
                Entrusted with the solemn responsibility of representing the Union of India as Central Government Counsel before the Punjab and Haryana High Court, Chandigarh, he has shouldered matters of immense national significance with distinction. His practice extends to the Supreme Court of India, where he has appeared in landmark constitutional and appellate proceedings that have shaped the course of Indian jurisprudence.
            </p>
            <p>
                As a member of the Himachal Pradesh High Court Bar Association, Shimla, he brings a diverse geographical and legal perspective that enriches his advocacy. From his very first appearance in 2009, he demonstrated the rare combination of intellectual rigour and courtroom eloquence that distinguishes the truly exceptional advocates of our time.
            </p>
        </div>
    </div>
</section>
```

- [ ] **Step 3: Open in browser. Mobile (375px): photo should be sticky, text scrolls over bottom third with gradient mask. Desktop (1440px): 40/60 side-by-side, photo sticks at top:100px. Verify drop-cap first letter renders in gold Cinzel.**

- [ ] **Step 4: Commit**

```bash
git add index-v2.html
git commit -m "feat: implement Scene 2 The Advocate with sticky photo mobile layout"
```

---

### Task 5: Scene 3 — The Record (Experience + Stats)

**Files:**
- Modify: `index-v2.html` — add Scene 3 CSS and HTML

Stats embedded in the experience section. Mobile: horizontal scroll-snap cards with pagination dots.

- [ ] **Step 1: Add Scene 3 CSS**

```css
/* ===== SCENE 3: THE RECORD ===== */
.scene-record {
    padding: 80px 24px;
    background: var(--navy);
}

.record-inner {
    max-width: 1100px;
    margin: 0 auto;
}

.record-header {
    text-align: center;
    margin-bottom: 48px;
}

.record-header .scene-label {
    font-family: 'Cinzel', serif;
    font-size: 11px;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 12px;
    display: block;
}

.record-header h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(28px, 4vw, 48px);
    color: var(--white);
    margin-bottom: 16px;
}

.record-header .accent-line {
    width: 60px;
    height: 2px;
    background: var(--gold);
    margin: 0 auto;
}

/* Stats row */
/* Stats — numbers animated via JS (requestAnimationFrame) for broad browser support */
.stats-row {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
    margin-bottom: 48px;
    padding-bottom: 40px;
    border-bottom: 1px solid rgba(201, 168, 76, 0.1);
}

.stat-item { text-align: center; }

.stat-number {
    font-family: 'Cinzel', serif;
    font-size: clamp(36px, 5vw, 52px);
    font-weight: 900;
    color: var(--gold);
    line-height: 1;
    margin-bottom: 4px;
}

.stat-label {
    font-family: 'Cinzel', serif;
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: rgba(245, 240, 232, 0.4);
}

/* Timeline — mobile: horizontal scroll-snap */
.timeline-scroll {
    display: flex;
    gap: 16px;
    overflow-x: auto;
    scroll-snap-type: x mandatory;
    -webkit-overflow-scrolling: touch;
    padding-bottom: 16px;
    scrollbar-width: none;
}

.timeline-scroll::-webkit-scrollbar { display: none; }

.timeline-card {
    flex: 0 0 85%;
    scroll-snap-align: start;
    background: rgba(201, 168, 76, 0.03);
    border: 1px solid rgba(201, 168, 76, 0.12);
    padding: 28px 24px;
    border-radius: 2px;
}

.timeline-card .card-year {
    font-family: 'Cinzel', serif;
    font-size: 12px;
    letter-spacing: 2px;
    color: var(--gold);
    margin-bottom: 10px;
    font-variant-numeric: tabular-nums;
}

.timeline-card .card-line { display: none; }

.timeline-card h4 {
    font-family: 'Playfair Display', serif;
    font-size: 20px;
    color: var(--white);
    margin-bottom: 8px;
    line-height: 1.3;
}

.timeline-card p {
    font-size: 15px;
    line-height: 1.7;
    color: rgba(245, 240, 232, 0.6);
}

/* Pagination dots */
.timeline-dots {
    display: flex;
    justify-content: center;
    gap: 8px;
    margin-top: 16px;
}

.timeline-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: rgba(201, 168, 76, 0.25);
    transition: background 0.3s, transform 0.3s;
}

.timeline-dot.active {
    background: var(--gold);
    transform: scale(1.3);
}

/* Desktop: vertical timeline */
@media (min-width: 769px) {
    .scene-record { padding: 120px 60px; }

    .stats-row { grid-template-columns: repeat(4, 1fr); }

    .timeline-scroll {
        display: flex;
        flex-direction: column;
        gap: 0;
        overflow: visible;
        scroll-snap-type: none;
    }

    .timeline-card {
        flex: none;
        width: 100%;
        display: grid;
        grid-template-columns: 120px 1px 1fr;
        gap: 28px;
        background: none;
        border: none;
        border-bottom: 1px solid rgba(201, 168, 76, 0.08);
        padding: 32px 0;
        border-radius: 0;
    }

    .timeline-card .card-year { text-align: right; padding-top: 4px; }

    .timeline-card .card-line {
        display: block;
        width: 1px;
        background: linear-gradient(to bottom, var(--gold), rgba(201, 168, 76, 0.15));
        position: relative;
    }

    .timeline-card .card-line::before {
        content: '';
        position: absolute;
        top: 8px;
        left: -4px;
        width: 9px;
        height: 9px;
        background: var(--gold);
        border-radius: 50%;
    }

    .timeline-dots { display: none; }
}
```

- [ ] **Step 2: Replace Scene 3 HTML placeholder**

```html
<!-- Scene 3: The Record -->
<section class="scene scene-record" id="record">
    <div class="record-inner">
        <div class="record-header" data-animate>
            <span class="scene-label">Professional Distinction</span>
            <h2>Career & Engagements</h2>
            <div class="accent-line"></div>
        </div>

        <div class="stats-row" data-animate id="statsRow">
            <div class="stat-item">
                <div class="stat-number" data-target="15" data-suffix="+">0</div>
                <div class="stat-label">Years of Practice</div>
            </div>
            <div class="stat-item">
                <div class="stat-number" data-target="3" data-suffix="">0</div>
                <div class="stat-label">Courts</div>
            </div>
            <div class="stat-item">
                <div class="stat-number" data-target="1000" data-suffix="+">0</div>
                <div class="stat-label">Cases Handled</div>
            </div>
            <div class="stat-item">
                <div class="stat-number" data-target="5" data-suffix="+">0</div>
                <div class="stat-label">Gov. Engagements</div>
            </div>
        </div>

        <div class="timeline-scroll" id="timelineScroll">
            <div class="timeline-card" data-animate>
                <div class="card-year">2009 &ndash; Present</div>
                <div class="card-line"></div>
                <div class="card-detail">
                    <h4>Advocate &mdash; Punjab & Haryana High Court, Chandigarh</h4>
                    <p>Commanding a comprehensive practice encompassing civil, criminal, constitutional, and service law matters. Renowned for incisive arguments and thorough preparation that have secured landmark outcomes.</p>
                </div>
            </div>
            <div class="timeline-card" data-animate>
                <div class="card-year">Ongoing</div>
                <div class="card-line"></div>
                <div class="card-detail">
                    <h4>Advocate &mdash; Supreme Court of India, New Delhi</h4>
                    <p>Appearing in matters of the highest constitutional import and complex appellate proceedings before the Apex Court. Entrusted with cases carrying profound implications for the nation's legal framework.</p>
                </div>
            </div>
            <div class="timeline-card" data-animate>
                <div class="card-year">Government</div>
                <div class="card-line"></div>
                <div class="card-detail">
                    <h4>Central Government Counsel &mdash; Union of India, State of Punjab & Punjab Mandi Board</h4>
                    <p>Entrusted by the Government of India to represent the Union and State in matters of critical national interest. Expert counsel on complex regulatory frameworks, agricultural market governance, and statutory compliance.</p>
                </div>
            </div>
        </div>

        <div class="timeline-dots" id="timelineDots">
            <div class="timeline-dot active"></div>
            <div class="timeline-dot"></div>
            <div class="timeline-dot"></div>
        </div>
    </div>
</section>
```

- [ ] **Step 3: Open in browser. Mobile (375px): stats in 2×2 grid, timeline cards swipeable horizontally, dots visible. Desktop: stats in a row of 4, timeline vertical with line/dot markers, dots hidden.**

- [ ] **Step 4: Commit**

```bash
git add index-v2.html
git commit -m "feat: implement Scene 3 The Record with stats and horizontal timeline"
```

---

### Task 6: Scene 4 — The Arena (Courts + Quote)

**Files:**
- Modify: `index-v2.html` — add Scene 4 CSS and HTML

Mobile: full-viewport scroll-snap. Desktop: triptych.

- [ ] **Step 1: Add Scene 4 CSS**

```css
/* ===== SCENE 4: THE ARENA ===== */
.scene-arena {
    background: #000;
}

/* Mobile: vertical scroll-snap */
.arena-gallery {
    scroll-snap-type: y proximity;
}

.arena-slide {
    height: 100vh;
    position: relative;
    overflow: hidden;
    scroll-snap-align: start;
}

.arena-slide-bg {
    position: absolute;
    inset: 0;
    background-size: cover;
    background-position: center;
    filter: saturate(0.3) brightness(0.4);
    transition: filter 0.5s ease;
}

.arena-slide-content {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    padding: 80px 24px 40px;
    background: linear-gradient(transparent, rgba(0, 0, 0, 0.85));
    z-index: 2;
}

.arena-slide-content h4 {
    font-family: 'Cinzel', serif;
    font-size: 14px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 8px;
}

.arena-slide-content p {
    font-family: 'Playfair Display', serif;
    font-size: 16px;
    font-style: italic;
    color: rgba(245, 240, 232, 0.7);
    line-height: 1.5;
}

/* Quote as final snap point */
.arena-quote {
    min-height: 60vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 60px 24px;
    background: var(--navy);
    scroll-snap-align: start;
}

.arena-quote blockquote {
    font-family: 'Playfair Display', serif;
    font-size: clamp(18px, 3vw, 32px);
    font-style: italic;
    color: rgba(245, 240, 232, 0.85);
    max-width: 700px;
    line-height: 1.6;
}

.arena-quote cite {
    display: block;
    margin-top: 20px;
    font-family: 'Cinzel', serif;
    font-size: 11px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--gold);
    font-style: normal;
}

/* Desktop: triptych */
@media (min-width: 769px) {
    .arena-gallery {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        scroll-snap-type: none;
    }

    .arena-slide {
        height: 500px;
        scroll-snap-align: unset;
    }

    .arena-quote {
        grid-column: 1 / -1;
        min-height: auto;
        padding: 80px 60px;
        scroll-snap-align: unset;
    }
}
```

- [ ] **Step 2: Replace Scene 4 HTML placeholder**

```html
<!-- Scene 4: The Arena -->
<section class="scene scene-arena" id="arena">
    <div class="arena-gallery">
        <div class="arena-slide" data-animate>
            <div class="arena-slide-bg" style="background-image: url('https://upload.wikimedia.org/wikipedia/commons/thumb/4/4c/Supreme_Court_of_India_-_Central_Wing.jpg/1280px-Supreme_Court_of_India_-_Central_Wing.jpg');"></div>
            <div class="arena-slide-content">
                <h4>Supreme Court of India</h4>
                <p>Guardian of the Constitution</p>
            </div>
        </div>
        <div class="arena-slide" data-animate>
            <div class="arena-slide-bg" style="background-image: url('https://upload.wikimedia.org/wikipedia/commons/thumb/3/3e/Punjab_and_Haryana_High_Court.jpg/1280px-Punjab_and_Haryana_High_Court.jpg');"></div>
            <div class="arena-slide-content">
                <h4>Punjab & Haryana High Court</h4>
                <p>Bedrock of his practice</p>
            </div>
        </div>
        <div class="arena-slide" data-animate>
            <div class="arena-slide-bg" style="background-image: url('https://upload.wikimedia.org/wikipedia/commons/thumb/8/80/High_Court_of_Himachal_Pradesh%2C_Shimla.jpg/1280px-High_Court_of_Himachal_Pradesh%2C_Shimla.jpg');"></div>
            <div class="arena-slide-content">
                <h4>Himachal Pradesh High Court</h4>
                <p>Justice amidst the Himalayas</p>
            </div>
        </div>
        <div class="arena-quote" data-animate>
            <blockquote>
                Where the law is upheld with integrity and the Constitution honoured in its truest spirit, there lies the foundation of a just and sovereign nation.
                <cite>&mdash; The Ethos of Advocate Rajbir Singh Attri</cite>
            </blockquote>
        </div>
    </div>
</section>
```

- [ ] **Step 3: Open in browser. Mobile (375px): each court fills viewport, scroll-snap locks on proximity, quote is final slide. Desktop: 3-column triptych with quote spanning below.**

- [ ] **Step 4: Commit**

```bash
git add index-v2.html
git commit -m "feat: implement Scene 4 The Arena with scroll-snap court gallery"
```

---

### Task 7: Scene 5 — The Impact (Bento Grid)

**Files:**
- Modify: `index-v2.html` — add Scene 5 CSS and HTML

Variable-size bento grid. Sportsman hero card spans 2 columns.

- [ ] **Step 1: Add Scene 5 CSS**

```css
/* ===== SCENE 5: THE IMPACT ===== */
.scene-impact {
    padding: 80px 24px;
    background: linear-gradient(180deg, var(--navy-mid), var(--navy));
}

.impact-inner {
    max-width: 1100px;
    margin: 0 auto;
}

.impact-header {
    text-align: center;
    margin-bottom: 48px;
}

.impact-header .scene-label {
    font-family: 'Cinzel', serif;
    font-size: 11px;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 12px;
    display: block;
}

.impact-header h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(28px, 4vw, 48px);
    color: var(--white);
    margin-bottom: 16px;
}

.impact-header .accent-line {
    width: 60px;
    height: 2px;
    background: var(--gold);
    margin: 0 auto;
}

.bento-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 16px;
}

.bento-card {
    background: rgba(201, 168, 76, 0.03);
    border: 1px solid rgba(201, 168, 76, 0.1);
    padding: 28px 24px;
    transition: border-color 0.4s ease;
}

.bento-card:hover { border-color: rgba(201, 168, 76, 0.3); }

.bento-card.hero-card {
    display: flex;
    gap: 20px;
    align-items: center;
}

.bento-card.hero-card .card-photo {
    width: 100px;
    height: 130px;
    flex-shrink: 0;
    background: rgba(201, 168, 76, 0.04);
    border: 1px solid rgba(201, 168, 76, 0.12);
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
}

.bento-card.hero-card .card-photo img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.bento-card .card-icon {
    font-size: 28px;
    margin-bottom: 12px;
}

.bento-card .card-role {
    font-family: 'Cinzel', serif;
    font-size: 10px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 6px;
}

.bento-card h4 {
    font-family: 'Playfair Display', serif;
    font-size: 18px;
    color: var(--white);
    margin-bottom: 8px;
    line-height: 1.3;
}

.bento-card p {
    font-size: 15px;
    line-height: 1.7;
    color: rgba(245, 240, 232, 0.55);
}

/* Mobile: 2-col for small cards */
.bento-small-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
}

.bento-small-grid .bento-card {
    text-align: center;
    padding: 20px 16px;
}

/* Desktop: 3-col bento */
@media (min-width: 769px) {
    .scene-impact { padding: 120px 60px; }

    .bento-grid {
        grid-template-columns: repeat(3, 1fr);
    }

    .bento-card.hero-card {
        grid-column: 1 / 3;
    }

    .bento-small-grid {
        display: contents;
    }
}
```

- [ ] **Step 2: Replace Scene 5 HTML placeholder**

```html
<!-- Scene 5: The Impact -->
<section class="scene scene-impact" id="impact">
    <div class="impact-inner">
        <div class="impact-header" data-animate>
            <span class="scene-label">Hallmarks of Excellence</span>
            <h2>Key Distinctions</h2>
            <div class="accent-line"></div>
        </div>

        <div class="bento-grid">
            <!-- Hero card: Sportsman -->
            <div class="bento-card hero-card" data-animate>
                <div>
                    <div class="card-role">Beyond the Courtroom</div>
                    <h4>Discipline, Service & Precision</h4>
                    <p>An accomplished pistol shooter affiliated with the Rifle Association of India, embodying the same discipline, precision, and unwavering focus that define his courtroom advocacy. His commitment to excellence in sport mirrors the tenacity and calm composure he brings to every legal battle.</p>
                </div>
                <div class="card-photo">
                    <div class="advocate-placeholder">
                        <div class="placeholder-icon" style="font-size:32px;">&#128248;</div>
                        <p style="font-size:8px;">Photo</p>
                    </div>
                </div>
            </div>

            <!-- Small card: Constitutional Authority -->
            <div class="bento-card" data-animate style="text-align:center;">
                <div class="card-icon">&#9878;</div>
                <h4>Constitutional Authority</h4>
                <p>Formidable voice in constitutional jurisprudence, fundamental rights, and writ jurisdiction.</p>
            </div>

            <!-- Small cards row -->
            <div class="bento-small-grid">
                <!-- Leadership: Public Helpline -->
                <div class="bento-card" data-animate>
                    <div class="card-icon">&#127760;</div>
                    <div class="card-role">Chairman</div>
                    <h4>Public Helpline Society</h4>
                    <p>NGO associated with the United Nations. Humanitarian causes & public welfare.</p>
                </div>

                <!-- Leadership: Sports Federation -->
                <div class="bento-card" data-animate>
                    <div class="card-icon">&#127941;</div>
                    <div class="card-role">President</div>
                    <h4>Panj Aab Sports Federation</h4>
                    <p>Youth empowerment & grassroots sports development across the region.</p>
                </div>
            </div>

            <!-- Small card: Government Trust -->
            <div class="bento-card" data-animate style="text-align:center;">
                <div class="card-icon">&#127963;</div>
                <h4>Government Trust</h4>
                <p>Central Government Counsel &mdash; defending sovereign interests of the Union of India.</p>
            </div>
        </div>
    </div>
</section>
```

- [ ] **Step 3: Open in browser. Mobile: hero card full-width, then 2-col pairs for leadership, then single cards. Desktop: 3-col bento with hero card spanning 2 cols.**

- [ ] **Step 4: Commit**

```bash
git add index-v2.html
git commit -m "feat: implement Scene 5 The Impact with bento grid layout"
```

---

### Task 8: Scene 6 — The Vision (Closing)

**Files:**
- Modify: `index-v2.html` — add Scene 6 CSS and HTML

Vision + values + footer merged into one quiet closing.

- [ ] **Step 1: Add Scene 6 CSS**

```css
/* ===== SCENE 6: THE VISION ===== */
.scene-vision {
    padding: 100px 24px 60px;
    background: linear-gradient(180deg, var(--navy), #050a14);
    text-align: center;
}

.vision-inner {
    max-width: 700px;
    margin: 0 auto;
}

.vision-header .scene-label {
    font-family: 'Cinzel', serif;
    font-size: 11px;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 12px;
    display: block;
}

.vision-header h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(28px, 4vw, 48px);
    color: var(--white);
    margin-bottom: 16px;
}

.vision-header .accent-line {
    width: 60px;
    height: 2px;
    background: var(--gold);
    margin: 0 auto 48px;
}

.vision-quote {
    font-family: 'Playfair Display', serif;
    font-size: clamp(18px, 2.5vw, 26px);
    font-style: italic;
    line-height: 1.7;
    color: rgba(245, 240, 232, 0.85);
    margin-bottom: 48px;
}

.values-line {
    display: flex;
    justify-content: center;
    gap: 16px;
    flex-wrap: wrap;
    padding: 20px 0;
    border-top: 1px solid rgba(201, 168, 76, 0.08);
    border-bottom: 1px solid rgba(201, 168, 76, 0.08);
    margin-bottom: 48px;
}

.values-line span {
    font-family: 'Cinzel', serif;
    font-size: 11px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: rgba(201, 168, 76, 0.6);
}

.values-line .dot {
    color: rgba(201, 168, 76, 0.2);
}

/* Footer (integrated) */
.vision-footer {
    padding-top: 32px;
}

.vision-footer .footer-name {
    font-family: 'Cinzel', serif;
    font-size: 22px;
    font-weight: 700;
    color: var(--gold);
    margin-bottom: 6px;
}

.vision-footer .footer-title {
    font-family: 'Cinzel', serif;
    font-size: 10px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: rgba(245, 240, 232, 0.35);
    margin-bottom: 20px;
}

.vision-footer .footer-associations {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    margin-bottom: 24px;
}

.vision-footer .footer-association {
    font-family: 'Cormorant Garamond', serif;
    font-size: 14px;
    color: rgba(245, 240, 232, 0.35);
}

.vision-footer .footer-divider {
    width: 40px;
    height: 1px;
    background: rgba(201, 168, 76, 0.2);
    margin: 20px auto;
}

.vision-footer .footer-motto {
    font-family: 'Playfair Display', serif;
    font-size: 16px;
    font-style: italic;
    color: rgba(245, 240, 232, 0.3);
    margin-bottom: 4px;
}

.vision-footer .footer-sanskrit {
    font-size: 14px;
    color: rgba(201, 168, 76, 0.3);
    margin-bottom: 24px;
}

.vision-footer .footer-copyright {
    font-size: 12px;
    color: rgba(245, 240, 232, 0.15);
}

@media (min-width: 769px) {
    .scene-vision { padding: 120px 60px 80px; }

    .vision-footer .footer-associations {
        flex-direction: row;
        justify-content: center;
        gap: 32px;
    }
}
```

- [ ] **Step 2: Replace Scene 6 HTML placeholder**

```html
<!-- Scene 6: The Vision -->
<footer class="scene scene-vision" id="vision">
    <div class="vision-inner">
        <div class="vision-header" data-animate>
            <span class="scene-label">Guiding Philosophy</span>
            <h2>Vision & Purpose</h2>
            <div class="accent-line"></div>
        </div>

        <p class="vision-quote" data-animate>
            "To uphold the sacred fabric of the rule of law, to fortify the democratic institutions that guard our republic, and to contribute with purpose and passion to the betterment of society &mdash; through the pursuit of legal excellence, the spirit of public service, and an enduring devotion to the constitutional ideals upon which this great nation was founded."
        </p>

        <div class="values-line" data-animate>
            <span>Integrity</span><span class="dot">&middot;</span>
            <span>Justice</span><span class="dot">&middot;</span>
            <span>Discipline</span><span class="dot">&middot;</span>
            <span>Leadership</span><span class="dot">&middot;</span>
            <span>Service</span>
        </div>

        <div class="vision-footer" data-animate>
            <div class="footer-name">Advocate Rajbir Singh Attri</div>
            <div class="footer-title">Senior Legal Practitioner &bull; Constitutional & Government Counsel</div>
            <div class="footer-associations">
                <span class="footer-association">Supreme Court of India</span>
                <span class="footer-association">Punjab & Haryana High Court, Chandigarh</span>
                <span class="footer-association">HP High Court Bar Association, Shimla</span>
            </div>
            <div class="footer-divider"></div>
            <div class="footer-motto">"Where there is righteousness, there is victory"</div>
            <div class="footer-sanskrit">&#2351;&#2340;&#2379; &#2343;&#2352;&#2381;&#2350;&#2360;&#2381;&#2340;&#2340;&#2379; &#2332;&#2351;&#2307;</div>
            <div class="footer-copyright">&copy; 2026 Advocate Rajbir Singh Attri. All rights reserved.</div>
        </div>
    </div>
</footer>
```

- [ ] **Step 3: Open in browser. Verify: vision quote centered, values as a typographic line with dots, footer integrated below with associations and Sanskrit motto. Background darkens to near-black at bottom.**

- [ ] **Step 4: Commit**

```bash
git add index-v2.html
git commit -m "feat: implement Scene 6 The Vision with integrated footer"
```

---

### Task 9: JavaScript — Interactions and Animations

**Files:**
- Modify: `index-v2.html` — add `<script>` before `</body>`

All JS: nav scroll effect, mobile menu, scene counter, IntersectionObserver for reveals, parallax, timeline dots.

- [ ] **Step 1: Add the script block before `</body>`**

```html
<script>
    // 1. Nav scroll effect
    const nav = document.getElementById('navbar');
    window.addEventListener('scroll', () => {
        nav.classList.toggle('scrolled', window.scrollY > 80);
    });

    // 2. Mobile menu
    const menuBtn = document.getElementById('menuBtn');
    const menuClose = document.getElementById('menuClose');
    const overlay = document.getElementById('navOverlay');
    const openMenu = () => { overlay.classList.add('open'); menuBtn.setAttribute('aria-expanded', 'true'); };
    const closeMenu = () => { overlay.classList.remove('open'); menuBtn.setAttribute('aria-expanded', 'false'); };
    menuBtn.addEventListener('click', openMenu);
    menuClose.addEventListener('click', closeMenu);
    document.querySelectorAll('.overlay-link').forEach(link => {
        link.addEventListener('click', closeMenu);
    });

    // 3. Smooth scroll for nav links
    document.querySelectorAll('a[href^="#"]').forEach(link => {
        link.addEventListener('click', (e) => {
            e.preventDefault();
            const target = document.querySelector(link.getAttribute('href'));
            if (target) target.scrollIntoView({ behavior: 'smooth', block: 'start' });
        });
    });

    // 4. Scene counter + reveal animations
    const scenes = document.querySelectorAll('.scene');
    const counter = document.getElementById('sceneCounter');
    const sceneObserver = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                // Update counter
                const idx = [...scenes].indexOf(entry.target) + 1;
                counter.textContent = idx + ' / ' + scenes.length;
                // Reveal animated elements within this scene
                entry.target.querySelectorAll('[data-animate]').forEach((el, i) => {
                    setTimeout(() => el.classList.add('visible'), i * 120);
                });
            }
        });
    }, { threshold: 0.2 });
    scenes.forEach(s => sceneObserver.observe(s));

    // 5. Parallax on Scene 2 photo (desktop)
    const photoWrap = document.querySelector('.advocate-photo-wrap');
    if (photoWrap && window.innerWidth >= 769) {
        let ticking = false;
        window.addEventListener('scroll', () => {
            if (!ticking) {
                requestAnimationFrame(() => {
                    const rect = photoWrap.getBoundingClientRect();
                    const offset = (window.innerHeight - rect.top) * 0.15;
                    photoWrap.style.transform = `translateY(${Math.max(0, offset)}px)`;
                    ticking = false;
                });
                ticking = true;
            }
        });
    }

    // 6. Stat counter animation
    let statsAnimated = false;
    const statsRow = document.getElementById('statsRow');
    const statsObserver = new IntersectionObserver((entries) => {
        if (entries[0].isIntersecting && !statsAnimated) {
            statsAnimated = true;
            statsRow.querySelectorAll('.stat-number[data-target]').forEach(el => {
                const target = +el.dataset.target, suffix = el.dataset.suffix;
                const duration = 1200, start = performance.now();
                const step = (now) => {
                    const progress = Math.min((now - start) / duration, 1);
                    const eased = 1 - Math.pow(1 - progress, 3);
                    el.textContent = Math.floor(eased * target) + suffix;
                    if (progress < 1) requestAnimationFrame(step);
                };
                requestAnimationFrame(step);
            });
        }
    }, { threshold: 0.3 });
    if (statsRow) statsObserver.observe(statsRow);

    // 7. Timeline dots (mobile)
    const timelineCards = document.querySelectorAll('.timeline-card');
    const dots = document.querySelectorAll('.timeline-dot');
    if (timelineCards.length && dots.length) {
        const dotObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const idx = [...timelineCards].indexOf(entry.target);
                    dots.forEach((d, i) => d.classList.toggle('active', i === idx));
                }
            });
        }, { threshold: 0.6, root: document.getElementById('timelineScroll') });
        timelineCards.forEach(c => dotObserver.observe(c));
    }
</script>
```

- [ ] **Step 2: Add reveal animation CSS (add to `<style>` block)**

```css
/* Reveal animations — applied by JS */
[data-animate] {
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.7s cubic-bezier(0.16, 1, 0.3, 1),
                transform 0.7s cubic-bezier(0.16, 1, 0.3, 1);
}

[data-animate].visible {
    opacity: 1;
    transform: translateY(0);
}
```

- [ ] **Step 3: Open in browser. Test all interactions:**
  - **Nav:** scrolls → glassmorphism appears
  - **Mobile menu:** tap hamburger → overlay opens, tap X or link → closes, page scrolls to section
  - **Scene counter:** scroll through page, counter updates from "1/6" to "6/6"
  - **Reveals:** elements fade in as scenes enter viewport, staggered within each scene
  - **Timeline dots:** swipe timeline cards on mobile, active dot updates
  - **Smooth scroll:** click nav links, page scrolls smoothly

- [ ] **Step 4: Commit**

```bash
git add index-v2.html
git commit -m "feat: add all JavaScript interactions and scroll-triggered reveals"
```

---

### Task 10: Final Polish and Swap

**Files:**
- Modify: `index-v2.html` — final adjustments
- Rename: `index-v2.html` → `index.html`

Review the full page end-to-end on mobile and desktop. Fix any spacing, overflow, or visual issues. Then replace the original.

- [ ] **Step 1: Full review at 375px (mobile). Check:**
  - Hero reveal sequence plays fully
  - No horizontal overflow anywhere
  - Scene 2: sticky photo + text overlay works
  - Scene 3: horizontal swipe + dots work
  - Scene 4: scroll-snap court gallery works
  - Scene 5: bento cards stack properly
  - Scene 6: text wraps cleanly
  - Nav overlay covers full screen

- [ ] **Step 2: Full review at 1440px (desktop). Check:**
  - Hero sequence, asymmetric Scene 2 layout
  - Vertical timeline in Scene 3
  - Triptych in Scene 4
  - 3-col bento in Scene 5
  - Inline nav links visible, scene counter hidden

- [ ] **Step 3: Test `prefers-reduced-motion` by adding `* { animation: none !important; }` temporarily. Verify all content is visible immediately with no hidden elements.**

- [ ] **Step 4: Fix any issues found in steps 1-3.**

- [ ] **Step 5: Replace original file**

```bash
mv index.html index-v1-backup.html 2>/dev/null; mv index-v2.html index.html
```

- [ ] **Step 6: Final commit**

```bash
git add index.html index-v1-backup.html
git commit -m "feat: complete cinematic redesign - 6-scene mobile-first scroll experience"
```

---

## Summary

| Task | Scene | What it builds |
|---|---|---|
| 1 | — | Scaffold, CSS variables, reduced motion, scene containers |
| 2 | — | Navigation with mobile overlay + scene counter |
| 3 | 1 | Cold Open hero with layered reveal sequence |
| 4 | 2 | The Advocate — sticky photo, asymmetric layout |
| 5 | 3 | The Record — stats + horizontal timeline |
| 6 | 4 | The Arena — scroll-snap court gallery + quote |
| 7 | 5 | The Impact — bento grid |
| 8 | 6 | The Vision — closing with integrated footer |
| 9 | All | JavaScript: menu, counter, reveals, parallax, dots |
| 10 | All | Final polish, testing, file swap |
