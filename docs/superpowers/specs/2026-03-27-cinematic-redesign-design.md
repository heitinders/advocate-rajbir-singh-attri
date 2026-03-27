# Cinematic Redesign — Advocate Rajbir Singh Attri Website

**Date:** 2026-03-27
**Status:** Approved
**Approach:** The Courtroom Documentary — 6 cinematic scenes, mobile-first, continuous scroll film

## Problem

The current site has solid content, fonts, and color palette (navy/gold/cream) but looks generically AI-generated:
- All 11+ sections use identical composition (centered label → centered heading → gold underline → content)
- Every animation is the same fade-up
- Card treatments repeat the same gold-border-on-hover pattern
- Emoji icons for achievements/values look clip-art-ish
- Mobile hamburger menu is broken (no drawer — links are `display: none` with no fallback)
- No section has a unique visual identity

## Design Direction

**Cinematic gravitas** — like an award-winning documentary intro. The site should feel like a continuous film, not a template with content swapped in. The first 5 seconds should evoke awe and authority.

## Constraints

- **Keep:** Fonts (Cinzel, Cormorant Garamond, Playfair Display), colors (navy/gold/cream palette, all CSS variables), all content/copy
- **Keep:** Single HTML file, no build step, no framework
- **Keep:** Emoji icons for now (can be replaced with SVGs later)
- **Mobile-first:** Most visitors are on mobile — design for mobile, adapt to desktop
- **No JS libraries:** CSS animations, native scroll-snap, IntersectionObserver, ~40 lines vanilla JS
- **Performance:** All animations GPU-composited (transform, opacity, clip-path). Respect `prefers-reduced-motion`.
- **Font loading:** Retain Google Fonts `display=swap`. Add `<link rel="preconnect" href="https://fonts.googleapis.com">` and `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` to head. The hero's 1.5s delay before text appears provides a natural buffer for font loading.
- **Copyright year:** Update from 2024 to 2026.

## Section Consolidation

| Before (15 elements, 11 sections) | After (6 scenes) |
|---|---|
| Preloader | **Scene 1: Cold Open** |
| Hero | ↑ |
| Gold Divider | _(removed)_ |
| Profile Section 1 | **Scene 2: The Advocate** |
| About Section | ↑ |
| Quote Banner | **Scene 4: The Arena** |
| Experience | **Scene 3: The Record** |
| Stats Bar | ↑ |
| Courts | **Scene 4: The Arena** |
| Profile Section 2 | **Scene 5: The Impact** |
| Achievements | ↑ |
| Leadership | ↑ |
| Vision | **Scene 6: The Vision** |
| Values | ↑ |
| Footer | ↑ |

## Scene 1: Cold Open (Hero)

The page loads to absolute black. No preloader spinner.

### Reveal Sequence (CSS keyframes with animation-delay)

| Time | Phase | Detail |
|---|---|---|
| 0.0–0.5s | DARKNESS | Pure black viewport. Creates tension. |
| 0.5–1.5s | COURT EMERGES | Supreme Court background fades in at ~8% opacity, desaturated and dark. Radial gradient draws focus to center. |
| 1.5–2.2s | THE SCALES | Gold circle border animates clockwise (stroke-dashoffset on SVG circle). Scales emoji fades in at center. One-time animation, not infinite spin. |
| 2.2–3.5s | THE NAME | "Senior Legal Practitioner" label fades in (small, gold, wide-tracked). Then "Advocate". Then "RAJBIR SINGH ATTRI" reveals via `clip-path: inset()` wipe left-to-right. Each line staggered 200ms. Gold gradient on the name. |
| 3.5–4.5s | CREDENTIALS LAND | Tagline fades in. Court badges cascade in one at a time from bottom (0, 100ms, 200ms delay). Scroll indicator (gold line only, no "Explore" text) appears last. Background court image rises to ~15% opacity. |

### Removed from current hero
- Preloader circle with pulsing glow
- Continuously rotating emblem rings (3 nested circles)
- Generic fadeUp on every element
- Scan-line overlay pattern (thin gold horizontal lines)
- "Explore" text on scroll indicator

### Mobile notes
- Name sized with `clamp(32px, 8vw, 72px)`
- Court badges stack vertically (flex-wrap)
- Clip-path wipe works identically at all sizes — CSS only
- Background image: `background-position: center 30%` to show court dome, not sky
- Entire sequence is CSS-only keyframes — no scroll dependency, no JS timing

## Scene 2: The Advocate (Profile + About)

Asymmetric layout: 40% photo / 60% text on desktop.

### Composition
- **Photo:** Profile portrait in a frame with only 2 corner accents (top-left, bottom-right — not all 4). Parallaxes at 0.7× scroll speed.
- **Text:** Section label "The Advocate", heading "A Formidable Presence in India's Corridors of Justice", gold accent line (left-aligned, not centered), then the consolidated about text.
- **Gold accent line:** `width: 40px; height: 2px; background: linear-gradient(90deg, gold, transparent)` — left-aligned, not centered.

### Transition in
Photo parallaxes upward at 0.7× as hero scrolls away. Text slides in from the right at 1×. Creates a "pulling apart" effect.

### Mobile
- Photo container: `position: sticky; top: 0; z-index: 1` — fills viewport width
- Text container: `position: relative; z-index: 2; margin-top: -33vh` — slides up over the photo's bottom third
- Gradient mask on text wrapper: `mask-image: linear-gradient(to bottom, transparent 0%, black 20%)`
- Photo releases from sticky naturally when its containing section scrolls out of viewport
- Section label overlaid on photo bottom

### Content consolidation
- Current "Profile Section 1" text + "About Section" text merged into one continuous read
- The about section's drop-cap first letter retained
- HP Bar Association membership absorbed into the about text as: "As a member of the Himachal Pradesh High Court Bar Association, Shimla, he brings a diverse geographical and legal perspective that enriches his advocacy." (from current About paragraph 3)

## Scene 3: The Record (Experience + Stats)

Stats embedded directly into the experience section — no separate gold gradient stats bar.

### Composition
- **Stats row** at the top of the scene: 4 stats in a horizontal row with counter animations
- **Timeline** below: Simplified to 3 entries (from 5) with year labels on the left, vertical line with dot markers, detail on the right
  - 2009–Present: Punjab & Haryana High Court (principal practice)
  - Ongoing: Supreme Court of India (constitutional & appellate)
  - Government: Central Government Counsel + Punjab Mandi Board + State of Punjab (consolidated)

### Counter animation
Use CSS `@property` to animate integers:
```css
@property --stat-years {
  syntax: '<integer>';
  initial-value: 0;
  inherits: false;
}
```
Triggered by IntersectionObserver adding a class. Browsers without `@property` support will display final stat values immediately (acceptable graceful degradation).

### Transition in
Stats counter-animate as they enter viewport. Timeline entries stagger in from left, 150ms apart.

### Mobile
- Stats: 2×2 grid with larger numbers
- Timeline: Horizontal scroll-snap cards. Each career entry is a full-width card. Pagination dots at bottom: N dot elements with `opacity: 0.3`, active dot highlighted via IntersectionObserver on each card (~5 lines JS, counted in budget). This is the ONE horizontal-scroll moment on the page — makes it memorable.

### Removed
- The gold gradient stats bar (separate section)
- 5 experience entries → 3 tighter ones
- "Role tag" pills (redundant with the heading)

## Scene 4: The Arena (Courts + Quote)

Courts become full-bleed images. The quote is woven in as a breather moment.

### Composition — Desktop
- Three court photos displayed as a triptych (3 columns, minimal gap)
- Each photo fills its column height with text overlaid at the bottom (court name + short evocative tagline)
- The quote section sits below the triptych with generous padding

### Composition — Mobile
- Full-viewport scroll-snap using `scroll-snap-type: y proximity` (not `mandatory` — proximity allows users to scroll past the section naturally without getting trapped)
- Scene 4 is a container with `height: auto` (not fixed) so it sits in the normal page flow
- Each court photo is `height: 100vh; scroll-snap-align: start` within the container
- Court name and tagline overlaid at bottom with gradient mask
- The quote is the final snap-point
- Most immersive moment on mobile

### Court taglines (replacing paragraph descriptions)
- Supreme Court of India — "Guardian of the Constitution"
- Punjab & Haryana High Court — "Bedrock of his practice"
- Himachal Pradesh High Court — "Justice amidst the Himalayas"

### Transition in — Desktop
Triptych columns stagger in from left to right, 200ms apart, using clip-path reveals. All three courts visible simultaneously — no cross-dissolve on desktop (that's the mobile treatment via scroll-snap).

### Removed
- Bordered card boxes around court photos
- Hover scale effect on cards
- Large decorative quote marks (the `::before`/`::after` 80px quote characters)
- Separate quote banner section

## Scene 5: The Impact (Achievements + Leadership + Sports)

A bento grid with variable card sizes — no more identical repeated cards.

### Grid layout — Desktop (3 columns)
| Position | Content | Size |
|---|---|---|
| Col 1-2, Row 1 | **Sportsman story** (hero card) — "Beyond the Courtroom" with Profile Photo 2 | 2 columns wide |
| Col 3, Row 1 | Constitutional Authority (achievement) | 1 column |
| Col 1, Row 2 | Public Helpline Society (Chairman) | 1 column |
| Col 2, Row 2 | Panj Aab Sports Federation (President) | 1 column |
| Col 3, Row 2 | Government Trust (achievement) | 1 column |

### Transition in
Cards stagger in from different directions — the large card slides from left, small cards scale up from center. 100ms apart. Feels like pieces assembling into a mosaic.

### Mobile
- Sportsman card: full-width, prominent (photo + text side by side)
- Remaining cards: 2-column pairs, full-width stacked
- Staggered fade-in from bottom, 150ms apart

### Content consolidation
- 6 achievement cards → 2 key achievements (Constitutional Authority, Government Trust)
- 2 leadership cards → kept as-is but in bento grid
- Profile Section 2 → becomes the hero card of this bento
- High-Profile Litigation, Competitive Marksmanship, Humanitarian Leadership, Sports Development achievements → absorbed into the hero card and leadership cards rather than separate entries (Humanitarian Leadership content already covered by Public Helpline Society leadership card)

## Scene 6: The Vision (Vision + Values + Footer)

Everything converges to stillness. The closing scene.

### Composition
- Section label "Guiding Philosophy" (small, gold, wide-tracked)
- Vision quote in large italic Playfair Display
- Values as a single typographic line: `Integrity · Justice · Discipline · Leadership · Service` — no emojis, no icons, just gold text separated by centered dots
- Thin separator
- Footer content: Name, title, court associations (text only, no dot icons), Sanskrit motto, copyright
- Background gradient darkens to near-black (#050a14)

### Transition in
Vision quote fades in slowly (800ms) and grows slightly (scale 0.97 → 1.0). Values line draws in from center outward. Footer fades in last. The journey ends in stillness.

### Mobile
Identical to desktop — text-centric, works at any width. Values wrap to 2-3 lines.

### Removed
- Emoji icons on values
- Gold dot markers on footer associations
- Separate footer border-top
- Vision section's decorative circle pseudo-elements

## Navigation

### Desktop
- Same as current: fixed nav with logo + links, glassmorphism on scroll
- Nav links updated to match Scenes 2-6: About, Record, Arena, Impact, Vision
- Scene 1 (Cold Open/Hero) has no nav link — it is the landing state

### Mobile (currently broken — must fix)
- **Progress indicator:** "1/6" at hero, incrementing as scenes enter viewport. Scene counter next to the menu button
- **Menu button:** Two-line minimal icon in a gold-bordered square
- **Overlay:** Full-screen dark overlay with large, tappable scene names
- **Active state:** Current scene highlighted in gold

## Technical Implementation

### CSS Techniques
| Feature | Technique |
|---|---|
| Hero reveal sequence | `@keyframes` with `animation-delay` |
| Name wipe | `clip-path: inset(0 100% 0 0)` → `inset(0 0 0 0)` |
| Emblem draw | SVG circle with `stroke-dashoffset` animation |
| Stat counters | `@property --counter` integer animation |
| Parallax | JS `scroll` listener with `requestAnimationFrame` (universally supported, ~10 lines) |
| Court gallery (mobile) | `scroll-snap-type: y mandatory` |
| Timeline cards (mobile) | `scroll-snap-type: x mandatory` |
| Section reveals | IntersectionObserver adding scene-specific CSS classes |
| Reduced motion | `@media (prefers-reduced-motion: reduce)` — all animations disabled, content shown immediately |

### JavaScript (~50 lines)
1. **IntersectionObserver** — triggers scene-specific reveal classes (already exists, needs varied animations instead of uniform fadeUp) (~10 lines)
2. **Scroll listener** — parallax transforms on Scene 2 photo, wrapped in `requestAnimationFrame` (~10 lines)
3. **Mobile menu toggle** — open/close full-screen overlay (~8 lines)
4. **Scene counter update** — IntersectionObserver updates "1/6" indicator as scenes enter viewport (~10 lines)
5. **Pagination dots** — IntersectionObserver on Scene 3 horizontal cards to highlight active dot (~5 lines)
6. **Smooth scroll** — nav link click handler (reuse existing pattern) (~5 lines)

### Performance
- HTML file: < 25KB (single file, no build step)
- External requests: 3 Google Fonts + 3 Wikipedia images (unchanged)
- JavaScript: ~50 lines inline, 0 dependencies
- All animations: GPU-composited (transform, opacity, clip-path only)
- Profile image placeholders: retain current placeholder divs with emoji icons. Frame corners and labels render identically around placeholders as they would around real images.
- `prefers-reduced-motion`: All elements render in their final animation state immediately. Hero background at 15% opacity, name fully visible, badges visible. No darkness phase, no staggered reveals. Implementation: `@media (prefers-reduced-motion: reduce) { [data-animate] { animation: none !important; opacity: 1; clip-path: none; transform: none; } }`
