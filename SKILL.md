# Ryall Graber Design System

Reusable brand + UI system for **Ryall Graber** — 9X IFBB Fitness Champion and hormone-health coach. Use for any new marketing page, landing page, email, deck, or prototype belonging to the Ryall Graber brand (`ryallgraber.com`), her masterclass landings, retreats, or the Cellgenic Cancún regenerative-medicine product.

## When to use

- Building a page, deck, prototype, or artifact for Ryall Graber, RyFit International, or Cellgenic Cancún
- Creating wellness/coaching editorial content that should match her established aesthetic
- Writing marketing copy in her voice

## Setup

1. **Read `README.md` first, in full.** It documents voice, content patterns, and every visual rule. Do not skip it; the system's personality lives there.
2. **Import `colors_and_type.css`** into any HTML you make: `<link rel="stylesheet" href="path/to/colors_and_type.css">`. It ships tokens, `@font-face` for Newsreader Display, and Google-font imports for Libre Franklin, Cormorant, Jost, Karla.
3. **Copy assets you need** from `assets/` (logos, portraits, retreats, press, testimonials, textures) into the artifact's folder. Never cross-reference outside the final artifact.
4. **Open the relevant UI kit** for fully-assembled sections you can lift:
   - `ui_kits/website/ui_kit.html` — main marketing site (cool cream, black/charcoal, Libre Franklin)
   - `ui_kits/masterclass/ui_kit.html` — masterclass / peptide / regenerative (warm cream, bronze gold, Cormorant + Jost)

## Pick the right family

| Surface | Ground | Accent | Display | Body |
| --- | --- | --- | --- | --- |
| ryallgraber.com, coaching, retreats, about | `--bg-canvas` white + `--bg-cream` bands | `--gold` `#a38c6a` | Newsreader 200/300 | Libre Franklin 300/400 |
| Masterclass, peptide, Cellgenic, emails | `--warm-cream` `#faf6f0` | `--bronze` `#b89c6e` | Cormorant 300/400 | Jost 300/400 |

Pick ONE family per artifact. Do not mix.

## Non-negotiables

- **No emoji.** Not ever.
- **No exclamation marks** in marketing copy.
- **Square corners** by default. Exceptions: `--radius-input: 2px`, `--radius-card: 8px` (credential/shop cards only), `--radius-full` (avatars only).
- **One gold per block.** Gold is never body copy.
- **Titles follow the two-beat pattern:** `Plain clause. *Italic clause.*` — see README "Emphasis pattern."
- **Eyebrows are uppercase + tracked 0.2–0.35em.** Buttons are uppercase + tracked 0.08–0.22em. Body is sentence case.
- **Animation is restrained:** 700ms fade-in-on-scroll for entries; 500ms hover fills on buttons. No bounces, no parallax, no autoplay.

## Structure

```
README.md                       # Brand/content/visual/iconography doc — read first
SKILL.md                        # This file
colors_and_type.css             # Tokens — import into every artifact
fonts/                          # Newsreader Display (self-hosted .woff)
assets/                         # Logos, portraits, retreats, press, testimonials, textures
preview/                        # Design-system review cards (colors/type/components/brand/spacing)
ui_kits/
  website/ui_kit.html           # Main marketing site sections
  masterclass/ui_kit.html       # Masterclass / peptide sections
```

## If you're missing something

Guidelines, photography standards, or brand PDFs aren't here yet — ask the user to attach them. Do not invent voice rules, new accent colors, or iconography that isn't already documented in `README.md`.
