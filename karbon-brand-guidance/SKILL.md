---
name: karbon-brand-guidance
description: "Apply Karbon's brand guidelines when creating slides, presentations, or any visual assets for Karbon employees. Use this skill whenever someone at Karbon asks you to make a slide deck, a presentation, a pitch deck, or any visual asset — even if they don't explicitly ask you to 'follow brand guidelines'. This skill ensures all outputs reflect the Karbon 'Built of Karbon' brand expression: the correct colors, typography, background system, layout principles, imagery guidance, and the 'Brutalist Luxe' aesthetic. Always consult this skill before generating any Karbon slides or visual content."
owner: Ian Clazie <ian.clazie@karbonhq.com>
department: General
scope: org
version: 1.0
last_updated: 2026-06-30
---

# Karbon Brand Guidance

## Brand Philosophy: Built of Karbon

Karbon's brand expression is called **"Built of Karbon"** (currently Brand Cycle 3 / BC3 2025–26). The overarching identity is **"unexpectedly and effortlessly charismatic"** — premium, sophisticated, intelligent, but also warm and human. Karbon rises above the "sea of sameness" in accounting software by being neither cold and sterile nor chirpy and cartoonish.

The aesthetic is called **Brutalist Luxe**: structure meets sophistication. Bold forms, grid logic, honest materiality, combined with refined elegance. Elemental, not ornamental. Every design choice should feel intentional — contrast, weight, polish, strength, and nuance working together.

---

## Typography

- **Primary font:** Metric by Klim Type Foundry
- **Official fallback for slides:** **Montserrat** (Google Fonts) — use this whenever Metric is unavailable, which is the case in most slide tools (Google Slides, PowerPoint, etc.)
- **Headline style:** Metric Semibold / **Montserrat Bold**, sentence case, tight line height (100% or less) — creates compact, impactful headline blocks
- **Body copy:** Metric Regular / **Montserrat Regular**, auto line height
- **Do not** use bold in paragraphs or high word-count placements
- Headlines may end with a full stop when written as complete sentences
- Do not substitute any other font — Montserrat is the only approved fallback for slides

---

## Color Palette

| Color   | Hex       | Usage frequency | Notes |
|---------|-----------|-----------------|-------|
| White   | `#FFFFFF` | 80% of backgrounds | Default for clarity, information-dense slides |
| Black   | `#000000` | 10% of backgrounds | Impact moments, bold CTAs, emotive copy |
| Coral   | `#EE7F73` | 5% of backgrounds | Signature differentiator — large flat backgrounds ONLY |
| Gold    | `#DDB88B` | 3% of backgrounds | Warmth, statistics, product imagery |
| Cobalt  | `#2522C1` | 2% of backgrounds | Energized intelligence, use sparingly |

### Color meaning
- **Coral** = spirit to challenge the status quo
- **Black** = confidence and authority
- **White** = direct, professional way of being
- **Gold** = results and outcomes customers can achieve
- **Cobalt** = energized intelligence

### Critical color rules
- **Coral must only appear as a large, full-bleed flat background** — never as text color, icon color, line, arrow, or small element. Exception: the approved coral CTA button.
- **Never use coral as a red substitute** (e.g. error messages)
- No gradients — all backgrounds are flat or 3D illustrated
- No colors outside the approved palette
- Avoid introducing new colors from outside the palette

### Text on color
- Black text on White ✓
- White text on Black ✓
- Black text on Coral ✓
- Black text on Gold ✓
- White text on Cobalt ✓
- White text on Gold is acceptable for large display text only

### Highlighting
On dark backgrounds, use **white** for the key term/phrase — white has higher contrast than gold against dark surfaces and therefore pops more effectively. Gold is used for supporting text on dark backgrounds, not the highlight. On light backgrounds (Coral, Gold), use **white** for the key term and **black** for everything else. A common mistake is using gold as the highlight on dark slides — avoid this.

---

## Background System

Karbon uses a layered material system for backgrounds. Think of it as a "Brutalist Luxe" ingredient set — balance is everything. Too many strong elements overwhelm; restraint is the rule.

### Flat Backgrounds (most common)
Use these for content-heavy slides where clarity is the priority:
- **White** (#FFFFFF) — 80% of the time. Default choice, especially for internal slides, detail pages, high information density.
- **Black** (#000000) — 10% of the time. High-impact moments. Avoid pairing with large amounts of small text.
- **Coral** (#EE7F73) — 5% of the time. Boldest statement; use sparingly for maximum impact.
- **Gold** (#DDB88B) — 3% of the time. Works well behind product imagery or key statistics.
- **Cobalt** (#2522C1) — 2% of the time. Premium/lush moments. Pairs well with white, gold, or black.

### 3D Background Illustrations

The actual brand background illustration files are bundled in `assets/backgrounds/`. Always use these real assets — never approximate them with code-drawn shapes. Here is the full catalogue:

#### Charcoal Macro — sweeping curved forms, close-up/macro perspective
These are calm, moody, sophisticated. Large curved surfaces filling the frame. Best used as full-bleed slide backgrounds where text needs breathing room and a relatively uncluttered area to sit on. Ideal for cover slides, section dividers, and high-impact statement slides.

- `Karbon_3D_Charcoal_Macro_1.png` — large arcing curves, upper-left to lower-right sweep
- `Karbon_3D_Charcoal_Macro_3.png` — three cylindrical forms, tightly composed
- `Karbon_3D_Charcoal_Macro_4.png` — flowing curved surfaces, strong diagonal energy

#### Charcoal Blocks — interlocking geometric block/hex structures
More structured and architectural than the Macro series. The blocks create a strong sense of solidity and interconnection. Good for section dividers, cover slides, and slides where the brand's structural side should come forward.

- `Karbon_3D_Charcoal_Blocks_2.png` — dense interlocking hex blocks, centred composition
- `Karbon_3D_Renders_25_R4_InterlockingBlocks_1_Shape2.png` — two interlocking hex clusters, more open composition
- `Karbon_3D_Renders_25_R4_InterlockingBlocks_2_Shape1.png` — single large hex block cluster, wider/flatter form

#### Alchemy — Black & Gold (use very sparingly)
The most premium asset. Charcoal blocks on the left transitioning to rich gold/bronze blocks on the right. Represents the rare, elevated state when everything aligns. Reserve for cover slides, closing slides, or the single most important statement in a deck. Overuse dilutes its meaning.

- `Karbon_3DExplore_Stage4_Blocks_1_BlackGold.png` — charcoal-to-gold hex block composition

### How to use backgrounds in slides
When building a slide with a 3D illustrated background:
1. Use the image as a full-bleed slide background (`slide.background = { path: "..." }`)
2. Ensure text is white (or gold for supporting lines) with sufficient contrast
3. Do not crop or tile — always full-bleed
4. Do not place the image as a floating element — it must be the background layer
5. The Macro series works best when text is placed in the darker/calmer areas of the image
6. The Blocks series works best with centred or left-aligned bold headlines

### Shapes philosophy
All shapes are abstract geometric forms — blocks, arcs, curves — symbolizing the core components of a thriving firm (people, tasks, systems, documents, data). They suggest cohesion without conformity. Never literal or overly symbolic.

---

## Logo & Monogram

Logo files are bundled in `assets/logos/`. Always use these real files — never approximate the logo with text or shapes.

### Which file to use
| File | Use when |
|------|----------|
| `L-Combination-Black-On-Transparent.png` | Light backgrounds (white, coral, gold) — full size |
| `L-Combination-Black-On-Transparent-Small.png` | Light backgrounds — pre-sized small (e.g. slide corner) |
| `Monogram-Black-On-Transparent.png` | Corner placement on light backgrounds — use this for slides |
| `Monogram-White-On-Transparent.png` | Corner placement on dark/coloured backgrounds — use this for slides |
| `L-Combination-White-On-Transparent.png` | Dark backgrounds (black, charcoal, cobalt, 3D illustrated) |
| `L-Combination-RGB-255-255-255bg.png` | When a solid white background version is explicitly needed |
| `Karbon-L-Combination-Black-On-Transparent.svg` | Vector — use for highest quality when the tool supports SVG |

### Logo usage rules
- The **full logo** (monogram + KARBON wordmark) is the default
- **Never** use the black logo on dark backgrounds — always switch to the white version
- **Never** use coral for the logo — black or white only
- Clear space = a square equal to the cap-height of the KARBON wordmark
- **Never:** distort, rotate, recolor, outline, rearrange, or remove the monogram from the wordmark
- **For slide corner placement:** Always use `Monogram-Black-On-Transparent.png` (light backgrounds) or `Monogram-White-On-Transparent.png` (dark/coloured backgrounds) — approximately 0.45" square, top-right corner. Never use the full combination lockup for corner placement on slides.
- **Rendering note:** On solid colour backgrounds (Coral, Gold), use the white monogram — the black transparent PNG can render with a visible background box in some tools.

---

## Slide Design Principles

### Layout
- Build on a strong **grid** foundation — structured, rational, deliberate
- Use **whitespace generously** — layouts should feel uncluttered and effortless
- Separate foreground content clearly from background material
- One dominant idea per slide; avoid information overload
- Headlines should be short, punchy, and carry presence

### Composition balance
Foreground materials (headlines, body copy, product imagery, customer photos, logos, video) sit clearly above background materials (3D illustrations or flat color fields). Don't let backgrounds compete with foreground content.

### Slide types to consider
- **Section dividers** — typically a 3D illustrated background (Charcoal, Sandstone, or Gold/Alchemy) with a bold white centered headline
- **Content slides** — White background with black text; structured grid layout
- **Impact/statement slides** — Black or Coral background; large white headline, minimal content
- **Data/stats slides** — White or Gold background; clear typographic hierarchy; use Gold to highlight the key number

---

## Slide Layouts (WIP Template Patterns)

These layouts reflect the current working template and should be used as the basis for any new slides.

### Universal elements (appear on all slides)
- **Karbon monogram** — top-right corner, small, black on light backgrounds / white on dark backgrounds
- **Left accent bar** — a narrow vertical Coral (#EE7F73) strip running the full height of the left edge. This is a consistent layout signature across content slides. It does NOT appear on full-bleed statement slides where the entire background is a brand color.

### Layout 1 — Simple title/content (white background)
- White background with left Coral accent bar
- Large bold headline top-left (Montserrat Bold)
- Smaller regular-weight subtitle or body text below
- Used for section openers or simple intro slides

### Layout 2 — Two-column content
- Left column (~40% width): large bold headline + optional short subtext
- Right column (~55% width): 2–3 items, each with a bold subheading and a short paragraph
- White background version: left Coral accent bar present
- Dark version: Charcoal 3D illustrated background, no accent bar, all text in white

### Layout 3 — Full-bleed statement slide
- Full-bleed flat color background: Gold, Coral, or Black+Charcoal 3D illustration
- Large bold headline, left-aligned or centered, spanning most of the slide
- Key phrase highlighted: on dark/Charcoal — key line in **White**, supporting text in **Gold**; on Gold or Coral background — key line in **White**, rest in **Black**
- Monogram top-right
- No left accent bar

### Layout 4 — Quote / testimonial slide
- Left panel (~55% width): Coral or Gold flat background with large opening quotation mark (❝), bold quote text in black, attribution (First name Last name / Job title, Company) in regular weight below
- Right column (~40% width): 2–3 supporting points with bold subheadings + paragraph text on white
- Monogram top-right
- No left accent bar — the left color panel is the visual anchor

### Key highlighting rule on colored/dark slides
- **Supporting lines** → Black (on Coral/Gold) or Gold (#DDB88B) (on Black/Charcoal)
- **Key emphasis line** → White on ALL backgrounds — white is always the highest contrast highlight
- Only ONE line gets the highlight treatment — never the entire headline

---

## Imagery Guidance

### Product UI
- Extract single, clear key messages from the UI
- Always shown in a positive, aspirational light
- Can be abstracted from the true UI so long as it captures the core benefit authentically

### Customer Photography
- Real people only; represent diversity
- Authentic, warm, inclusive, relatable, collaborative feel
- **Do not** use stock photography of people to represent customers or Karbon employees in marketing/advertising
- Stock and AI-generated portraits are acceptable as avatars in illustrative product imagery only

### Stock/AI-generated imagery (for editorial use)
✓ Real and relatable feel; simple and human; diverse representation  
✗ No cliché stock poses (overly happy models pointing at screens)  
✗ No unnatural angles (bird's eye, extreme low angles)  
✗ No stylised, dark, heavily filtered, or overtly edited images  
✗ No outdated technology  

---

## Common Mistakes to Avoid

1. **Using Coral for anything other than a large flat background** — the most common brand error
2. **Overusing Gold** (especially the 3D Alchemy material) — its power comes from rarity
3. **Too many strong background elements at once** — balance is everything; one bold material at a time
4. **Using Gold text as a highlight on dark slides instead of Gold for the key term and White for the rest** — Gold highlights the key phrase, White is the body/supporting text
5. **Introducing off-brand colors** — the palette is intentionally restricted
6. **Placing the logo on busy backgrounds** without clear contrast
7. **Cluttered slides** — Karbon's aesthetic is uncluttered, effortless, deliberate
8. **Using Coral on the monogram** — the monogram is always black or white only
9. **Gradients** — not part of the Karbon visual system; all backgrounds are flat or textured 3D

---

## Quick Reference: Slide Checklist

Before finalizing any Karbon slide or deck, verify:

- [ ] Background is from the approved palette or 3D material system (Charcoal/Sandstone/Gold)
- [ ] Coral is only used as a full-bleed flat background (if used at all)
- [ ] Typography is Metric (or an approved substitute) — Semibold for headlines, Regular for body
- [ ] Headlines use tight line height; body copy uses auto line height
- [ ] Text color has high contrast with background (Black on light; White on dark)
- [ ] Gold text used only for highlighting key terms on dark slides (not body text)
- [ ] Logo/monogram is black or white only, with clear space respected
- [ ] Background does not compete with foreground content
- [ ] Layout feels uncluttered, grid-based, and deliberate
- [ ] No off-brand colors, gradients, or decorative elements introduced
- [ ] If images are used: authentic, diverse, non-cliché photography only

---

## Tone Reminder (for slide copy)

Even though this skill focuses on visual design, slide copy should reflect Karbon's voice:
- **Intelligent** — clear and precise, not dumbed down or hyperbolic
- **Clear** — fewest possible words without losing meaning
- **Thoughtful** — considered, not prescriptive
- **Effortlessly charismatic** — confident, natural, no jargon or wordplay

---

## Questions & Escalation

For brand questions, feedback, or cases requiring bespoke judgment, direct employees to:
**Ian Clazie**, Design Director, Brand & Marketing Design (BMD)
