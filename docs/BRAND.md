# BRAND.md — Undercurrent Solutions

> This file defines the visual identity, voice, and design language for Undercurrent Solutions. It is designed to be read by AI coding tools (Claude Code, Cursor, Codex) alongside the forked `TASTE-SKILL.md`. The taste-skill governs *how* to build; this file governs *what* to build and *who* we are.

---

## 1. Brand Identity

**Name:** Undercurrent Solutions
**Wordmark:** "UNDERCURRENT" set in the condensed display font (Bebas Neue or equivalent), UPPERCASE, no logomark/icon. The wordmark IS the logo.
**Tagline options** (use contextually):
- "Intelligence beneath the surface."
- "AI strategy. Quietly powerful."
- "The current that moves everything."

**Positioning:** Undercurrent Solutions is a boutique AI consultancy. We build AI systems, strategies, and products for organizations that need to move faster than their industry. We are not a chatbot vendor or a "prompt engineering" shop. We are engineers and strategists who understand both the technical substrate and the business layer.

**Personality (3 words):** Precise. Quiet. Relentless.

**What we are NOT:**
- We are not loud, hype-driven, or trend-chasing
- We do not use AI buzzwords as decoration ("leverage AI to synergize your pipeline")
- We do not look like every other AI company (no purple gradients, no neural network illustrations, no robot mascots, no "futuristic" stock photos)
- We do not explain ourselves more than necessary

---

## 2. Visual Identity

### 2.1 Color Palette

The palette is drawn from the Akira (1988) theatrical poster: warm white paper, near-black type, and one precise accent.

| Token | Hex | Usage |
|---|---|---|
| `--bg-primary` | `#FAFAF8` | Page ground. The "paper." 70%+ of surface area. |
| `--bg-secondary` | `#F2F1EE` | Subtle section differentiation. Sparingly. |
| `--text-primary` | `#1A1A1A` | Headlines, body copy, wordmark, structural borders. |
| `--text-secondary` | `#555555` | Secondary copy, descriptions, less critical text. |
| `--text-tertiary` | `#999999` | Metadata labels, dates, coordinates, credit lines. |
| `--accent-primary` | `#D42B2B` | Akira Red. ONE CTA per page. One hover state. One highlight. That's it. |
| `--accent-secondary` | `#2B4B8C` | Signal Blue. Tiny metadata accents. Optional. |
| `--border` | `#E0DFDC` | Hairline dividers. |
| `--border-dark` | `#1A1A1A` | Structural dividers (nav bottom border, section breaks). |

**Hard rules:**
- No gradients. No glows. No neon. Flat color only.
- No dark mode. The warm white ground is the brand's physical material.
- Akira Red appears maximum 3 times per full page scroll.
- Never use pure black `#000000`. Always `#1A1A1A`.
- No additional colors without explicit approval.

### 2.2 Typography

**Display — "AKIRA" tier:**
- Font: `Bebas Neue` (Google Fonts)
- Weight: 400 (the only weight available — it reads as bold due to the condensed letterforms)
- Usage: Headlines, section titles, hero statements, wordmark
- Size range: 48px (mobile section titles) → 200px (desktop hero)
- Transform: UPPERCASE always
- Letter-spacing: 0 to -0.02em
- Line-height: 0.9 to 1.0

**Body — "Credits" tier:**
- Font: `DM Sans` (Google Fonts)
- Weights: 400 (body), 500 (emphasis), 700 (bold — use rarely)
- Usage: Paragraphs, descriptions, button labels
- Size: 16-18px desktop, 15-16px mobile
- Line-height: 1.55
- Color: `--text-primary` or `--text-secondary`

**Metadata — "Film credits" tier:**
- Font: `JetBrains Mono` (Google Fonts)
- Weight: 400
- Usage: Labels, dates, coordinates, version numbers, footer credits, navigation links
- Size: 10-12px
- Transform: UPPERCASE
- Letter-spacing: 0.08em to 0.12em
- Color: `--text-tertiary`

**Google Fonts load string:**
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@400;500;700&family=JetBrains+Mono:wght@400&display=swap" rel="stylesheet">
```

**CSS custom properties:**
```css
:root {
  --font-display: 'Bebas Neue', 'Anton', 'Arial Narrow', sans-serif;
  --font-body: 'DM Sans', 'Outfit', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', 'Space Mono', monospace;
}
```

### 2.3 Spacing System

Based on an 8px grid with generous multipliers:

| Token | Value | Usage |
|---|---|---|
| `--space-xs` | `8px` | Tight gaps between metadata items |
| `--space-sm` | `16px` | Spacing within component groups |
| `--space-md` | `32px` | Standard content padding |
| `--space-lg` | `64px` | Section internal padding |
| `--space-xl` | `128px` | Section vertical separation |
| `--space-2xl` | `192px` | Hero section breathing room |
| `--space-3xl` | `256px` | Maximum section gap |

**Philosophy:** When in doubt, add more space, not less. The brand's identity lives in its emptiness. A section that feels "too empty" is probably correct.

### 2.4 Imagery Guidelines

**Photography style (when used):**
- High contrast, desaturated, cool-toned
- Architectural and structural subjects (buildings, infrastructure, machines, cityscapes)
- Shot from unexpected angles (extreme low, extreme high, close-up details)
- No stock photos of people smiling at laptops
- No AI-generated illustration
- Placeholder approach: solid color rectangles with a thin 1px border are preferable to bad stock photography

**Graphic elements:**
- Thin 1px lines used as compositional dividers
- Large-scale type as visual texture (the "bleed word" technique)
- Small colored bars (2px × 20px) used as accent markers — reference Image 3 from the Akira poster collection (the modernist treatment with tiny red/blue/orange bars)
- No icons beyond simple text characters (→ ↗ © ↓)
- No illustration. No decorative SVGs. No abstract shapes.

---

## 3. Voice & Copy

### Tone
- Direct. Short sentences. No filler.
- Confident without being arrogant — we state what we do, not how great we are.
- Technical fluency worn lightly — we can go deep but default to clarity.
- The copy should feel like it was written by someone who doesn't need your attention.

### Copy patterns

**Headlines:** One short statement. 3-6 words maximum. Declarative, not questioning.
- ✓ "AI that moves with you."
- ✓ "Build what's next."
- ✓ "Strategy. Systems. Speed."
- ✗ "Ready to transform your business with cutting-edge AI solutions?"
- ✗ "We help companies leverage the power of artificial intelligence."

**Body copy:** 1-2 sentences per block. Say the thing and stop.
- ✓ "We design and deploy AI systems for organizations that can't afford to wait. From strategy through production, we build what matters."
- ✗ "At Undercurrent Solutions, we are a team of passionate AI experts dedicated to helping businesses of all sizes harness the incredible potential of artificial intelligence to drive innovation, efficiency, and growth across their organizations."

**Metadata / labels:** Terse. Technical. Almost coded.
- ✓ `STRATEGY` · `SYSTEMS` · `DEPLOYMENT`
- ✓ `EST. 2024` · `SAN FRANCISCO`
- ✓ `VIEW WORK →`
- ✗ `Click here to learn more about our amazing services!`

### Banned words and phrases
- "Leverage" (as a verb)
- "Cutting-edge"
- "Game-changer"
- "Synergy" / "synergize"
- "Revolutionize"
- "Harness the power of"
- "Best-in-class"
- "End-to-end" (unless describing a specific technical pipeline)
- "Passionate" / "passionate team"
- "Solutions" in running copy (it's in the name — don't repeat it)
- "AI-powered" as an adjective for everything

---

## 4. Page Templates

### 4.1 Landing Page Structure

```
┌─────────────────────────────────────────────────┐
│  UNDERCURRENT            WORK  ABOUT  CONTACT   │  ← Nav: display font left, mono links right
│─────────────────────────────────────────────────│
│                                                 │
│                                                 │
│   ██████████████████                            │
│   ██  HEADLINE   ██          EST. 2024          │  ← Hero: massive condensed type, asymmetric
│   ██████████████████          SAN FRANCISCO     │
│                                                 │
│   One sentence subline               [CTA →]   │
│                                                 │
│   C U R R E N T  (huge, opacity 0.04, behind)   │  ← Bleed word as texture
│                                                 │
│─────────────────────────────────────────────────│
│                                                 │
│  01                                             │
│  WHAT WE BUILD          Description text here.  │  ← Section: number + title left, copy right
│                         Short and direct.       │
│  ─────────────────────────────────────────────  │
│  AI Strategy            One line description.   │  ← Items separated by thin rules
│  ─────────────────────────────────────────────  │
│  System Architecture    One line description.   │
│  ─────────────────────────────────────────────  │
│  Deployment & Ops       One line description.   │
│                                                 │
│─────────────────────────────────────────────────│
│                                                 │
│  02                                             │
│  SELECTED WORK                                  │
│                                                 │
│  ┌──────────────────┐                           │
│  │                  │   PROJECT TITLE            │  ← Image + overlapping text block
│  │    [IMAGE]       │   Brief description.      │
│  │                  │   VIEW →                  │
│  └──────────────────┘                           │
│                                                 │
│─────────────────────────────────────────────────│
│                                                 │
│                                                 │
│        "A single statement about our            │
│         philosophy. Two sentences max."         │  ← Philosophy: generous space, larger body type
│                                                 │
│                                                 │
│─────────────────────────────────────────────────│
│                                                 │
│  UNDERCURRENT SOLUTIONS     CONTACT             │
│  ──────────────────────     ──────────          │  ← Footer: film credit style
│  AI Strategy & Systems      hello@undercurrent  │
│  San Francisco, CA          @undercurrent       │
│  © 2026                     LinkedIn ↗          │
│                                                 │
└─────────────────────────────────────────────────┘
```

### 4.2 Interior Page (About, Work, etc.)
Same structural principles: massive display type for the page title, generous spacing, content organized by thin rules rather than cards, scattered metadata for texture. Interior pages can be slightly denser than the landing page (VISUAL_DENSITY effectively 3-4) but must never feel "filled."

### 4.3 Blog / Writing
- Title in display font at hero scale
- Date and reading time in metadata font, positioned to the side or above
- Body copy set at 20px with a max-width of 680px for optimal line length
- Pull quotes set in display font at 40-60px, Akira Red color, breaking the column width
- No sidebar. No "related posts" grid. Just the text.

---

## 5. What Undercurrent Looks Like vs. What It Doesn't

### It looks like:
- The Akira (1988) theatrical poster — spare white ground, red and black, condensed heavy type
- A Swiss typographic poster from the 1960s — grid discipline, scale contrast, sans-serif authority
- A gallery exhibition catalog — restrained, precise, more empty than full
- A Japanese design studio's portfolio — clean, confident, culturally literate

### It does NOT look like:
- A Y Combinator startup landing page (gradient hero, feature grid, social proof logos)
- Vercel/Linear dark-mode minimalism (we are light-mode, warm, analog-feeling)
- A "cyberpunk" gaming site (no neon, no scanlines, no glitch effects, no dark backgrounds)
- A Framer template (no pill buttons, no bento grids, no glassmorphism)
- Any AI company website that uses purple (OpenAI, Anthropic, etc. — we are deliberately not this)

---

## 6. File Usage

Place both files in your project root:
```
your-project/
├── BRAND.md          ← This file. Identity, voice, specific rules.
├── TASTE-SKILL.md    ← Forked taste-skill. Technical design system.
├── src/
└── ...
```

When prompting your AI:
```
Read and follow both BRAND.md and TASTE-SKILL.md.
BRAND.md defines who we are and what we look like.
TASTE-SKILL.md defines how to build it technically.
If there is a conflict, BRAND.md wins.
```
