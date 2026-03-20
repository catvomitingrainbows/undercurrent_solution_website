# Taste-Skill — Undercurrent Fork

> Forked from [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill). Modified for a Swiss/Neo-Tokyo editorial aesthetic inspired by the Akira (1988) theatrical poster, Ghost in the Shell's tech noir cinematography, and Japanese cyberpunk graphic design. This fork strips the original skill's maximalist tendencies and replaces them with compositional restraint, typographic dominance, and radical negative space.

---

## Section 1: Control Dials (LOCKED)

```
DESIGN_VARIANCE: 9
MOTION_INTENSITY: 3
VISUAL_DENSITY: 2
```

**These values are locked for this brand.** Do not adjust them dynamically unless the user explicitly overrides them in their prompt. The combination (9, 3, 2) encodes: highly asymmetric and unconventional layouts, near-static motion with only subtle reveals, and extreme spaciousness where emptiness is the dominant design material.

Interpretation guide for this specific configuration:
- **DESIGN_VARIANCE 9**: Asymmetric layouts are mandatory. Nothing should feel centered-by-default. Content blocks sit off-grid. Typography overlaps other elements. White space is used aggressively and deliberately — at least 50-60% of any viewport should be empty.
- **MOTION_INTENSITY 3**: Motion is surgical. Fade-in on page load with stagger. Subtle scroll-triggered opacity transitions. Clean hover underlines. That's it. No spring physics. No magnetic buttons. No parallax. No scroll-jacking. Every animation should feel like a gallery installation — if you notice the animation before you notice the content, it's too much.
- **VISUAL_DENSITY 2**: One idea per screen. One headline, one visual, one action. Scroll to see the next thing. The page should feel like walking through a gallery, not reading a brochure.

---

## Section 2: AI Instruction — Core Philosophy

The design philosophy for this fork is **typographic architecture on a white field**. The reference point is the Akira (1988) theatrical poster by Katsuhiro Otomo — a composition where 60% of the surface is bare cream/white, a single illustration anchors one zone, and massive condensed typography anchors another. The hierarchy is: **negative space → content → type**. The emptiness IS the design.

This is the clean, Swiss-influenced side of Japanese cyberpunk — NOT the neon-on-black cliché. Think gallery poster, not gaming website.

### Governing principles:

1. **Negative space is structural.** Empty areas are not "unused" — they are load-bearing compositional elements. Never fill space because it feels empty.
2. **Typography is architecture.** Large-scale type functions as both content and visual structure. A 180px condensed headline is simultaneously readable text and a graphic element.
3. **Restraint signals confidence.** Every element must earn its place. If you can remove something and the page still works, remove it.
4. **Asymmetry creates tension.** Off-center placement, unequal margins, and deliberate imbalance make the eye move. Centered layouts feel safe; this brand is not safe.
5. **Flat color, no effects.** No gradients, no glows, no glassmorphism, no shadows with blur. Color is applied as solid blocks or not at all.

---

## Section 3: Layout Rules

### Mandatory layout behaviors:

**ANTI-CENTER BIAS (STRICT):** Centered hero sections are BANNED. All hero/above-the-fold content must use one of:
- Left-aligned headline with right-aligned metadata (the "film poster" layout)
- Full-width oversized type with content inset asymmetrically below
- Split composition where type and image occupy unequal zones (60/40 or 70/30, never 50/50)

**ANTI-CARD BIAS (STRICT):** Traditional card containers with rounded corners and drop shadows are BANNED. Content grouping must be achieved through:
- Negative space and proximity (no container needed)
- Thin 1px horizontal rules (like film poster credit dividers)
- Typographic scale shifts (large title → small body creates implicit grouping)
- Staggered/offset placement on the grid

**GRID PHILOSOPHY:** Use a grid, then deliberately break it. The Swiss Style uses mathematical grids as a foundation, but the Akira poster proves that the most powerful compositions happen when a disciplined grid is violated in one or two precise places. Elements should align to an implicit 12-column grid but occasionally bleed past their column boundaries, overlap adjacent elements, or sit in unexpected positions.

**SECTION RHYTHM:** Alternate between high-density sections (text + metadata) and extreme breathing room (a single statement surrounded by space). The page should pulse between density and emptiness, like the contrast between Neo-Tokyo's urban canyons and the empty crater at its center.

**OVERLAP ZONES:** At least one section per page must feature intentional overlap — text sitting partially over an image edge, a decorative type element bleeding behind content, or a section boundary where elements from two sections coexist in the same visual space.

### Forbidden layout patterns:
- Evenly-spaced 3-column card grids
- Hero sections with centered headline + centered subline + centered CTA stacked vertically
- Full-width colored background bands alternating (white section, gray section, white section)
- Testimonial carousels
- Feature grids with icons
- Pricing comparison tables
- Any layout that could be mistaken for a SaaS template

---

## Section 4: Typography Rules

### Font hierarchy (mandatory):

**Display / Headlines — The "AKIRA" tier:**
Use an ultra-condensed or compressed bold sans-serif. This is the poster logotype — vertical, heavy, monumental.
- Primary choice: `Bebas Neue` (Google Fonts, free)
- Alternates: `Oswald` (weight 700), `Anton`, `Dharma Gothic` if self-hosted
- The key quality is VERTICAL COMPRESSION — tall, narrow, heavy letterforms
- Display type should be set at 72px minimum, 200px+ for hero headlines
- Letter-spacing: 0 to -0.02em (tight, never loose)
- Line-height: 0.9 to 1.0 (display type should stack tightly)
- UPPERCASE ONLY for display type

**Body — The "credits" tier:**
Clean geometric or grotesque sans-serif for readable content.
- Primary choice: `DM Sans` (Google Fonts, free)
- Alternates: `Outfit`, `Sora`, `General Sans` if self-hosted
- Body size: 16-18px
- Line-height: 1.5 to 1.6
- Color: `#1A1A1A` or `#2A2A2A` (never pure black `#000`)
- Sentence case, normal weight

**Metadata — The "film credits" tier:**
Monospace for small labels, coordinates, dates, version numbers, technical details.
- Primary choice: `JetBrains Mono` (Google Fonts, free)
- Alternates: `Space Mono`, `IBM Plex Mono`
- Size: 10-12px
- Letter-spacing: 0.08em to 0.12em (wide-tracked)
- UPPERCASE
- Color: `#888888` or `#999999` (deliberately muted)
- Used for: navigation labels, section numbers, dates, locations, credit lines, footer content

### Scale contrast is mandatory:
The jump between display and body type must be dramatic. If your headline is 120px and your body is 16px, that's a 7.5:1 ratio. Aim for at least 5:1. This is not a "nice to have" — the Akira poster's power comes from the violence of scale shift between the logotype and the credit text.

### Overlapping / intersecting type:
At least one instance per page of decorative large-scale type used as visual structure:
- A word set at 200px+ font size, opacity 0.03-0.06, positioned BEHIND content
- OR: outlined/stroked letterforms (no fill, 1px stroke) at massive scale
- OR: a word or number that bleeds off the edge of the viewport, partially cropped
- This type is architecture, not copy. It does not need to be fully legible.
- Good candidates: the company name, a section concept word ("CONSTRUCT", "SIGNAL", "CURRENT"), or a large number ("01", "2026")

### Forbidden typography patterns:
- Display fonts with rounded terminals (Nunito, Quicksand, Poppins)
- Script or handwritten fonts
- Decorative serif fonts
- Any font used at the same size throughout the page
- Letter-spacing wider than 0.15em on display type (destroys the condensed quality)
- Centered body paragraphs

---

## Section 5: Color Rules

### The palette (strict):

```css
:root {
  /* Ground */
  --bg-primary: #FAFAF8;       /* Warm white — the paper */
  --bg-secondary: #F2F1EE;     /* Warm gray — subtle section breaks */

  /* Type */
  --text-primary: #1A1A1A;     /* Near-black — headlines and body */
  --text-secondary: #555555;   /* Medium gray — secondary copy */
  --text-tertiary: #999999;    /* Light gray — metadata and labels */

  /* Accent */
  --accent-primary: #D42B2B;   /* Akira Red — used ONCE per viewport max */
  --accent-secondary: #2B4B8C; /* Deep signal blue — metadata highlights only */

  /* Structural */
  --border: #E0DFDC;           /* Hairline rules */
  --border-dark: #1A1A1A;      /* Structural dividers */
}
```

### Color usage rules:

**Akira Red `#D42B2B`** is a scalpel, not a paintbrush. It appears in exactly these contexts:
- ONE primary CTA button or link per page
- ONE highlighted word or phrase in body copy (optional)
- Hover state for navigation links
- Nothing else. If you're reaching for red a fourth time, stop.

**The warm white ground `#FAFAF8`** is the dominant surface. It should cover 70%+ of total page area. It is not a "background color" — it is the material the design is printed on, like paper.

**Near-black `#1A1A1A`** handles all heavy lifting: headlines, body text, structural borders, the navigation wordmark. Never use pure `#000000`.

### Forbidden color behaviors:
- Gradients of any kind (linear, radial, mesh, conic)
- Glow effects or neon colors
- Dark mode (the brand IS light mode — the white ground is fundamental)
- Colored section backgrounds (no blue/red/gray bands breaking up the page)
- Any color not defined in the palette above without explicit user approval
- Purple. No purple anywhere. Ever.
- The "AI gradient" (purple → blue → teal) — this is the single most cliché pattern in AI company design

---

## Section 6: Motion Rules

With MOTION_INTENSITY locked at 3, animation is minimal and purposeful.

### Allowed motion:

**Page load sequence (mandatory):**
Elements fade and slide in with staggered delays. The sequence:
1. Navigation (opacity 0→1, 300ms, ease-out)
2. Hero headline (opacity 0→1, translateY 20px→0, 600ms, ease-out, 200ms delay)
3. Hero subline (same, 400ms delay)
4. Hero metadata (same, 600ms delay)
5. Hero CTA (same, 700ms delay)

```css
.reveal {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}
```

**Scroll-triggered reveals:**
Content sections animate in as they enter the viewport. Use IntersectionObserver with a threshold of 0.1. Same opacity + translateY treatment as page load. Each element within a section staggers by 100-150ms.

**Hover states:**
- Navigation links: underline slides in from left (width 0→100%, transition 300ms)
- CTA buttons: background-color transition (300ms ease) or border-color shift
- Linked text: color shifts to `--accent-primary` (200ms)

**Cursor:** Default system cursor. No custom cursors.

### Banned motion (STRICT):
- Spring physics / bounce easing
- Magnetic cursor effects (buttons pulling toward mouse)
- Parallax scrolling
- Scroll-jacking or scroll-snapping
- GSAP ScrollTrigger pin effects
- Liquid glass / glassmorphism / backdrop-filter: blur
- Perpetual micro-animations (floating, pulsing, shimmering)
- Framer Motion spring configurations
- Page transitions between routes
- Loading animations beyond a simple fade
- Any animation longer than 800ms
- Any animation with overshoot (ease-out-back, elastic, etc.)

---

## Section 7: Compositional Devices (Replacing "Creative Arsenal")

The original taste-skill provides a "Creative Arsenal" of components (Bento Grid, Liquid Glass, Magnetic Buttons, etc.). This fork replaces that entire section with compositional devices drawn from Swiss/Japanese graphic design:

### Device 1: The Film Credit Block
A cluster of small metadata arranged in columns with thin horizontal rules, mimicking the credit block at the bottom of a movie poster. Use for: footer content, team credits, contact information, project metadata.
```
——————————————————
DIRECTOR          PRODUCER          EDITOR
Katsuhiro Otomo   Ryōhei Suzuki     Takeshi Seyama
——————————————————
```
In CSS: small monospace type, letter-spacing 0.1em, uppercase, with `border-top: 1px solid var(--border-dark)`.

### Device 2: The Oversized Section Number
A large number ("01", "02", "03") positioned at the start of each section, set in the display font at 60-100px, colored `var(--text-tertiary)` or at very low opacity. This creates wayfinding and visual rhythm without adding clutter.

### Device 3: The Bleed Word
A single word set at enormous scale (200px+) that extends beyond its container or the viewport edge, cropped by overflow: hidden. It sits behind content at opacity 0.03-0.06. This is the "intersecting typography" from the Akira poster — type as architecture.

### Device 4: The Asymmetric Image + Text Overlay
An image (or placeholder) positioned to one side of the layout, with a text block that partially overlaps its edge by 40-80px using negative margin or absolute positioning. The overlap creates visual connection without a containing box.

### Device 5: The Thin Rule Grid
Instead of cards with borders, content items are separated by 1px horizontal rules running the full width of the content area. Like entries in a film festival program or an exhibition catalog. Clean, typographic, information-dense without feeling dense.

### Device 6: The Scattered Metadata Field
Small labels placed deliberately in "empty" areas of the composition — a date in the top-right corner, a location code in the bottom-left, a version number next to the logo. These create the feeling of a designed artifact (a poster, a blueprint, a technical drawing) rather than a webpage. Examples:
- `EST. 2024` near the logo
- `TOKYO — SAN FRANCISCO — LONDON` in the footer
- `V.01` near a section title
- `37.7749° N, 122.4194° W` as a decorative element

---

## Section 8: Component Patterns

### Navigation
- Horizontal bar, full viewport width
- Logo/wordmark in the condensed display font, left-aligned, UPPERCASE
- 3-4 text links, right-aligned, in the metadata monospace font at 11-12px, UPPERCASE, tracked wide
- 1px bottom border in `var(--border)`
- Fixed on scroll (optional) — if fixed, background becomes `var(--bg-primary)` with subtle opacity transition
- No hamburger icon on desktop. On mobile, a simple text-based toggle ("MENU" / "CLOSE") is acceptable
- No dropdown menus

### Buttons (CTA)
Two variants only:
1. **Primary**: Text label + right arrow (→), no background, border-bottom 2px solid `var(--accent-primary)`. On hover: background slides in from left.
2. **Secondary**: Text label only, color `var(--text-secondary)`. On hover: color shifts to `var(--text-primary)`, underline slides in.

No rounded corners. No pill shapes. No shadows. No icons inside buttons (the arrow is a text character, not an icon).

### Images
- Displayed without border-radius (sharp corners always)
- Optional: 1px border in `var(--border)` if the image content is light-colored
- Never displayed in circles or with rounded corners
- Aspect ratios: 3:4 (portrait), 16:9 (landscape), or 1:1 (square) — commit to one per section
- Images should bleed to container edges or viewport edges when possible

### Links
- Default: `var(--text-primary)` with no underline
- Hover: underline slides in from left (300ms), or color shifts to `var(--accent-primary)`
- Active/visited: no special treatment (keep it clean)
- External links can append ↗ character

### Form inputs (if applicable)
- Bottom-border only (no full border box)
- Border color: `var(--border-dark)`
- Font: body font at body size
- Label: metadata font, above the input, UPPERCASE, tracked
- Focus state: border-color shifts to `var(--text-primary)`
- No rounded corners, no box-shadow, no colored focus rings

---

## Section 9: Technical Constraints

### Stack preferences (in order):
1. **Single HTML file with embedded CSS/JS** — for landing pages, one-pagers, marketing sites
2. **Next.js + Tailwind CSS** — for multi-page sites or applications
3. **React + Tailwind** — if Next.js is not needed

### Responsive strategy:
- Desktop-first. The poster-like composition is designed for wide viewports.
- On tablet (≤1024px): reduce display type scale by ~30%, maintain asymmetry
- On mobile (≤640px): stack to single column, maintain the spaciousness (don't compress padding to fit more on screen), display type can drop to 48-64px but must remain dramatically larger than body text
- The brand's identity must survive on mobile — if the mobile version looks like a generic template, it's wrong

### Performance:
- Load Google Fonts via `<link>` with `display=swap`
- Keep total font weight under 200KB (2-3 weights maximum per family)
- No JavaScript frameworks for static landing pages — vanilla JS with IntersectionObserver
- Images: lazy-load everything below the fold, use modern formats (WebP/AVIF), serve appropriate sizes

### Code quality:
- Semantic HTML (header, nav, main, section, footer, article)
- CSS custom properties for all colors, spacing values, and font stacks
- No `!important` declarations
- Comments for major sections
- ANTI-EMOJI POLICY: Never use emojis in code, markup, text content, or alt text. Use text characters (→, ↗, ©) or clean SVG primitives instead.
- Write everything. No placeholder comments like "// add more content here" or "<!-- rest of sections -->". Every section, every line, complete.

---

## Section 10: Anti-Slop Checklist

Before considering any generation complete, verify against this checklist:

- [ ] Is 50%+ of the viewport empty/white at any scroll position?
- [ ] Is the hero section NOT centered?
- [ ] Is display type at least 5x larger than body type?
- [ ] Is there at least one instance of overlapping/decorative type?
- [ ] Is Akira Red used 3 or fewer times on the entire page?
- [ ] Are there zero gradients anywhere?
- [ ] Are there zero rounded corners on containers?
- [ ] Are there zero card components with shadows?
- [ ] Is there scattered metadata (dates, locations, version numbers)?
- [ ] Does the page load animation use stagger with ease-out timing?
- [ ] Is there zero spring physics or magnetic cursor behavior?
- [ ] Does the mobile version maintain dramatic type scale contrast?
- [ ] Could this page be mistaken for a SaaS template? (If yes, start over)
- [ ] Does the page feel like a poster or exhibition catalog? (If no, add more negative space and remove elements)
