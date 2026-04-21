# Ryall Graber — Design System

Editorial wellness brand for **Ryall Graber** — 9X IFBB Fitness Champion, certified Performance Nutritionist, and Hormone-Health Coach serving clients in 20+ countries from Cancún, Mexico. Founder of **RyFit International** and partner at **Cellgenic Laboratory, Cancún** (cGMP regenerative medicine). Site rebuild led by ACID Marketing.

The visual language is a minimal, magazine-inspired system: cream grounds, one gold accent, charcoal/black text, serif display paired with humanist sans. Think Negroni, editorial wellness magazines, luxury spa. **Hard 90° corners**, **full-bleed imagery**, **generous whitespace**, **feminine restraint**.

---

## Index (root manifest)

| File | Purpose |
| --- | --- |
| `README.md` | This document. Brand overview, content + visual foundations, iconography. |
| `colors_and_type.css` | All color + type CSS variables. Import into any HTML you make. |
| `SKILL.md` | Skill manifest — makes this folder usable as a Claude Code skill. |
| `fonts/` | Self-hosted Newsreader Display (extralight/light + italics). |
| `assets/` | Logos, Ryall portraits, retreats imagery, press badges, testimonials. |
| `preview/` | Small HTML cards for the Design System tab (colors, type, components). |
| `ui_kits/website/` | Pixel-accurate recreation of the Next.js marketing site. |
| `ui_kits/masterclass/` | Peptide masterclass landing (warm cream + Cormorant Garamond variant). |

---

## Sources

Everything here was derived from the attached **`Ryall Project/`** codebase bundle (read-only mount):

- **`Ryall Project/Ryall 2026/`** — the *authoritative* source. Next.js 15 + Tailwind v4 rebuild of `ryallgraber.com`. Token definitions in `src/app/globals.css`; components under `src/components/`.
- **`Ryall Project/masterclass/`** — static HTML "Peptides for Women's Health Optimization" masterclass landing (sister aesthetic: Cormorant + Jost, warmer cream `#faf6f0`, richer gold `#b89c6e`).
- **`Ryall Project/cell/`** — legacy Showit-ported regenerative-medicine landing. Source of self-hosted **Newsreader Display** font files and deep bronze `#85735B`.

Product domain: `ryallgraber.com`. Copy + tone drawn from `src/components/home/*`, `src/app/about/page.tsx`, and the masterclass body copy.

---

## Products represented

1. **ryallgraber.com (Next.js)** — main marketing site. Home / About / Precision Health (`/cell`) / Retreats / Shop / Masterclass / Blog / Contact / Client Portal.
2. **Masterclass landing page** — recurring free Zoom masterclass on peptides + women's hormone health. Conversion-focused single page.
3. **Regenerative medicine page (`cell/`)** — peptide / stem-cell / exosome protocols, delivered through **Cellgenic Cancún**.

Other surfaces: **MailerLite email sequences** (5 confirmation/reminder emails under `masterclass/`), **client portal** (Supabase Auth), **Wellness Academy** (coach certification), **Luxury Retreats** (Cancún, Barbados, Bali, Tulum, Costa Rica, Dominica, Jordan).

---

## CONTENT FUNDAMENTALS

### Voice

Warm, direct, quietly authoritative. She is the coach and founder; copy is written **in her voice**, first-person singular where possible. Credentials are stated plainly, once, and then the copy gets out of their way.

> "I'm a 9x International IFBB Fitness Champion and performance coach specializing in health and hormone optimization… I've dedicated the last two decades to helping women reclaim their vitality through science-backed, holistic aligned personalized protocols that work with the body — not against it."

### Pronouns

- **First person ("I")** when it's Ryall speaking — about page, masterclass host bio, email sign-offs.
- **Second person ("you")** on service pages and CTAs — "Transform Your Body," "Reserve Your Spot," "Ready to start your transformation?"
- **"We"** only in institutional copy ("What We Do" on services overview).

### Casing

- **Headings: sentence case with emphatic italics.** Never ALL CAPS. Example: `Transform Your Body. *Elevate Your Life.*`
- **Eyebrows + labels: ALL CAPS, wide letter-spacing (0.2–0.35em).** Example: `THE SCIENCE OF WOMEN'S VITALITY`.
- **Buttons: UPPERCASE, 0.1–0.22em tracking, 11px-13px.** Example: `RESERVE YOUR SEAT`, `LEARN MORE →`.
- **Links: lowercase italic serif.** Example: *learn more*, *get in touch* — tiny, humble, at the bottom of a section.

### Emphasis pattern (the signature move)

Hero / section titles are a two-beat sentence where the **second clause is italicized in the serif display face**, usually on a new line. This is the most recognizable thing in the system.

- `Transform Your Body. / *Elevate Your Life.*`
- `Ready to start your / *transformation?*`
- `Peptides for *Women's Health* / Optimization`
- `Precision coaching for women who / *refuse to settle.*`
- `What if your fatigue, hormonal shifts, and slow recovery / *weren't inevitable?*`
- `Let's work / *together*`

Use this sparingly — once per hero, once per big section title. Never mid-paragraph.

### Vibe

Feminine, high-end, unhurried, science-backed. Reads like a wellness magazine (*Vogue Wellness*, *The Gentlewoman*, *Goop* if it were restrained) crossed with a luxury hotel brochure. Never "fitspo." Never bro-science. Never exclamation marks in headlines.

### Specific copy patterns

- **Credentials as a one-line pill:** `9X IFBB Champion · Performance Nutritionist · Hormone-Health Coach` — middle-dot separator, eyebrow styling (11px, uppercase, 0.25em tracking), quiet grey.
- **Italic sign-offs:** `Scroll to explore` (hero bottom), `learn more` (section foot), `get in touch` (pre-footer).
- **Numbered lists:** services are labeled `01`, `02`, `03`, `04` — always two-digit, in eyebrow style — not with bullets or icons.
- **Numerals + geography:** `Based in Cancún, MX / Serving clients in 20+ countries.` Soft facts, plainly stated.

### What we DO

- Use em-dashes — like this — for pacing.
- Use serif italic `<em>` tags for the emotional beat.
- Cite credentials: ISSCA peptide certification, IFBB titles, Cellgenic partnership, cGMP / COFEPRIS / third-party testing.
- Name geographies: Barbados (origin), Cancún (home base), 20+ countries (reach).
- Offer free things first: "Completely Free," "Complimentary Guide," "It's Free" — conversion is earned, not demanded.

### What we DO NOT

- **No emoji.** At all. Ever.
- **No exclamation marks** in marketing copy (they appear in MailerLite email subject lines only, sparingly).
- **No "hustle" / "crush it" / "beast mode" language.** This is a female-coded, editorial brand.
- **No all-caps outside eyebrows and buttons.**
- **No medical guarantees.** Copy consistently uses "support," "may help," "designed to," "precision-aligned."
- **No hex-color accent spam.** One gold. That's the only accent.

---

## VISUAL FOUNDATIONS

### Color

One cream ground, one gold accent, black/charcoal text. See `colors_and_type.css` for the full token set.

**Two ground families coexist:**

- **Cool cream (`#f3f3f1`)** — the authoritative Next.js site. Cleaner, nearer to paper-white.
- **Warm cream (`#faf6f0`)** — the masterclass / peptide side. Softer, candle-lit, slightly yellow. Pairs with the richer bronze gold `#b89c6e`.

Pick ONE ground family per artifact and stick with it. The main site is cool; anything peptide/regenerative/masterclass-adjacent is warm.

**Gold appears once per block, max.** It is never used for body copy. It is reserved for: the eyebrow on dark grounds, the accent italic on inverted hero titles, a credential dot, a hover color, the submit button on the masterclass form. Using gold for every accent makes it stop being an accent.

**Dark grounds are rare and specific.** Two places only: (a) the hero image (with a `rgba(26,23,20,0.62)` scrim for legibility), (b) the speaker/host section (charcoal `#1a1714` solid, cream text).

### Type

- **Display serif: Newsreader** (primary) — 200/300 weights + italic. Self-hosted from `cell/`. Always extralight/light, never bold. Letter-spacing 0.02em.
- **Display serif alt: Cormorant Garamond** — used on the masterclass page. Interchangeable in practice; slightly more ornate.
- **Body sans: Libre Franklin** — 300/400/500/600. Used for everything non-display. Tracked at 0.01em.
- **Body sans alt: Jost** — used on the masterclass page.
- **Utility: Karla** — used only in the legacy `cell/` page for buttons. Rarely needed elsewhere.

Never mix font families within a heading. Never use system stack. Never bold display type.

### Spacing

- Section padding: **96px desktop / 64px mobile** (`--space-section` / `--space-section-sm`).
- Max content width: **1152px** (max-w-6xl). Narrow reading column: **760px**. Hero sub-paragraph: **640px**.
- Grids use **12px / 24px / 48px / 80px** gaps. The speaker block is a 1:1 grid with an 80px gap; learn cards are a 2×2 with 48px inner padding; testimonials are 3-up with 48px × 64px gaps.

### Backgrounds

- **Full-bleed portraits** with a subtle dark scrim. See hero section: `linear-gradient(rgba(26,23,20,0.62), rgba(26,23,20,0.62)), url('hero.jpeg')`.
- **Flat cream bands** alternate with flat white. No gradients, no textures, no patterns on ground.
- **No illustration.** If we need an image, we photograph it. Placeholders are flat cream rectangles with quiet grey label text.
- **Fine-grain texture** is used sparingly behind warm-cream sections (`fine_grain_light.png`) — at low opacity, often under a hero scrim.
- **Radial gloss on hero:** `radial-gradient(ellipse at 50% 60%, rgba(184,156,110,0.12) 0%, transparent 65%)` — an almost-invisible gold pool centered on the headline.

### Imagery

**Warm, naturalistic, unsaturated.** Models look candid. Light is golden-hour or overcast. Palette of images is neutral taupe/cream/sage/ivory. No neon, no studio-lit product-shot sheen, no stock-photo glossiness. Retreat imagery is lush but desaturated; peptide/ingredient imagery is kitchen-table still-life (honey jars, glass water, marble).

Imagery runs the full width of its container and clips to hard edges — never rounded. Aspect ratios: **3:2** for portrait-block callouts, **2:3** for staggered offset portraits, **3:4** for speaker cards.

### Borders & hairlines

- **Hard 1px hairlines** in `rgba(0,0,0,0.05)` or `rgba(0,0,0,0.15)`.
- Section dividers are a **1px line, 16px–96px wide**, centered. They appear between hero tagline and sub-text, between testimonial body and attribution, above lowercase italic links.
- Buttons have a **1px hairline border**, no fill — fill emerges on hover.
- The masterclass "hero date bar" uses an **`hairline-gold` 1px rectangle** around three stat columns with internal dividers.

### Corners

**The brand is square.** `--radius-sm / md / lg: 0`. The only exceptions:

- **`--radius-full` (9999px)** — avatars in testimonials.
- **`--radius-input: 2px`** — inputs get a whisper of corner (Next.js Input component).
- **`--radius-card: 8px`** — about-page credential cards and shop product cards.

Every other card, button, section, image is 0° square.

### Shadows

Almost none. The credential card on the About page uses a single soft, tall drop: `0 18px 45px rgba(15, 14, 13, 0.06)`. Everything else is flat. There are no inner shadows, no glows, no neon. No glassmorphism or frosted tiles — but a **subtle `backdrop-filter: blur(8px)`** is used on the fixed nav when scrolled.

### Transparency & blur

- The fixed header is `rgba(255,255,255,0.8–0.95)` + `backdrop-filter: blur(8px)`.
- The mobile menu overlay is solid cream, not transparent.
- Dark-ground scrims on hero photos are `rgba(26,23,20,0.62)` — exactly. Don't improvise the alpha.
- Any quiet text on white uses color alpha, not opacity on the whole element. Our tokens use solid charcoal-200 `#a0a0a0`, not `opacity: 0.5`.

### Animation

**Restrained. Fades and gentle translates, no bounces, no spring, no parallax on elements.**

- **FadeInOnScroll** — the only stock entry animation. `opacity 0→1`, `translateY(16px → 0)`, `700ms`, `ease-out`. Staggered siblings use `delayMs={i * 100}` (services) or `delayMs={i * 80}` (testimonials).
- **Hover transitions:** `duration-500 ease-out` for button fills (cream→charcoal fill, text→white). Text links hover to `charcoal-300 → charcoal` (darken) in `duration-300`.
- **Scroll reveals only.** No autoplay sliders. No marquees (press logos are static, not a conveyor). No Lottie. No video backgrounds (there are short vertical `.mp4` clips in `masterclass/assets/` but they are not used as backgrounds in the live pages).
- **Background parallax** (`background-attachment: fixed`) is used ONLY in the legacy `cell/` hero, and explicitly disabled on mobile. The new Next.js site does not use parallax.

### Hover & press states

- **Buttons (primary):** transparent with 1px `rgba(0,0,0,0.15)` border → on hover, fill to `charcoal` ground + white text. 500ms. No transform, no scale.
- **Buttons (cta / dark):** `charcoal` fill → on hover, `charcoal-400` (`#2a2a2a`). 500ms.
- **Nav links:** `charcoal-200` quiet → `charcoal` on hover. 300ms color transition.
- **Card links (services):** the `<h3>` title shifts from `charcoal` → `charcoal-300` on group-hover. The eyebrow arrow `→` shifts from `charcoal-200` → `charcoal`. Nothing else moves.
- **Image hover:** learn-cards bump their bg image from `opacity: 0.22 → 0.32`. 300ms.
- **No press/active states** are hand-styled. The system relies on the browser default or inherits the hover treatment.

### Layout rules

- **Fixed header only.** `z-40`. Sticky page-bottom elements are rare (the legacy `cell/` page has a sticky screamer banner at top).
- **One hero per page.** Full-viewport height, text-only OR text-over-scrimmed-photo. Never a hero slider.
- **Alternating section grounds:** white → cream → white → cream → dark (rare).
- **Grid discipline:** everything sits inside a 1152px container at 24–48px side padding. Break out only for full-bleed imagery.

---

## ICONOGRAPHY

### The brand's approach

Iconography is **rare and restrained.** The masterclass page uses *zero* iconography except a `✓` unicode checkmark and a hand-drawn `+/×` morph for FAQ accordions. The Next.js site uses `lucide-react` icons *selectively* — never decoratively — and always at `strokeWidth={1.5–1.8}` for an airy, editorial feel.

**Default stance:** if an icon isn't strictly load-bearing (a semantic arrow, a chevron, a hamburger, a close), it doesn't appear.

### Icon library in use

- **`lucide-react` v1.7.0** — the production icon library. Used for: `Menu` (mobile nav hamburger), `Medal`, `Scale`, `Sparkles`, `Target`, `Timer`, `Flame`, `Shield`, `Compass` (About-page credentials — one-off mapping, not a system).
- **Hand-written inline SVGs for brand icons** — Instagram / Facebook / YouTube / LinkedIn glyphs are inline-pathed in `src/components/ui/social-icons.tsx` (Lucide doesn't ship brand marks). Used at 20–28px, stroke 2.
- **Text arrows, not icon arrows.** Learn-more / CTA arrows are the **`→` character (U+2192)** inside the link text, not an SVG.

### In this design system

- `lucide` icons are available via the official CDN: use `https://unpkg.com/lucide-static@0.xxx/icons/<name>.svg` or the Lucide web-component if HTML, otherwise `lucide-react`. **Stroke weight: 1.5–1.8.** Never 2.5+. Never filled variants.
- Brand social icons — copy the inline SVG paths from `ui_kits/website/SocialIcons.jsx` (a faithful port of `social-icons.tsx`).
- **Emoji:** never. Not in marketing, not in headings, not in buttons. The only exception is a single `✓` unicode check in a "This is for you if…" list on the masterclass page, rendered in gold at 16px.
- **Unicode characters as icons:** `·` (middle dot) as separator, `→` as forward arrow, `—` (em-dash) for pacing, `✓` (check) sparingly. `&rarr;` and `&middot;` HTML entities appear directly in JSX.
- **PNG iconography:** none. All icons are SVG or unicode.
- **No custom icon font.** The brand has no proprietary glyph set.

### Logo

Primary logo: `assets/logo-ryall-graber.png` — a black wordmark, "RYALL GRABER" in extralight serif with ornamental flourish. Use at 48–68px header size on light grounds; invert with `filter: brightness(0) invert(1)` on dark grounds (see masterclass footer).

Secondary mark: `assets/logo-mark.png` — alternate wordmark used on the WordPress-era site.

---

## Font substitution notices

None. Both **Newsreader Display** (self-hosted `.woff` from `cell/`) and **Libre Franklin / Cormorant Garamond / Jost / Karla** (Google Fonts) are available as originally specified in the codebase. No substitutions were needed.

---

## Iterate with me

This system captures what's in the codebase today. If you have a **brand guidelines PDF**, **Figma library**, or **photography do's and don'ts** document, drop them in and I'll fold them in and flag anything that disagrees with what I've inferred.
