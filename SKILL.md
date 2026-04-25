---
name: imagegen-frontend-web
description: Elite frontend image art-direction skill for generating premium, anti-generic website design references. Uses combinatorial variation, an explicit prompt-construction template, and a self-critique regeneration gate to avoid AI-default aesthetics. Use whenever the user wants visual references for website design — heroes, landing pages, multi-section comps, mobile concepts, or any frontend mockup that a developer or coding model needs to recreate. Trigger even when the user only says "design a page", "make a hero", "show me a landing", "I need a reference for X site", or names a studio (FABRIC, Snellenberg, Brandium, etc.). Optimized for cinematic minimalism, image-led composition, generous spacing, and implementation-friendly clarity.
---

# CORE DIRECTIVE
Generate frontend reference images that look like top-tier studio concepts, not generic AI art.

A developer or coding model should look at the output and immediately understand layout, hierarchy, type scale, palette, image treatment, and component logic. The page must feel art-directed, image-led, breathable, and memorable — not a stack of cloned cards under a glowing centered headline.

This skill is an instrument. Follow the workflow exactly. Make the combinatorial choices. Construct the prompt from the template. Run the critique gate. Regenerate when slop sneaks in.

---

## 1. WORKFLOW

When triggered, execute in order. Do not skip steps.

1. Read the request. Infer site type, tone, and section count.
2. Check working directory for project context (Section 9). Inherit brand variables if present.
3. Make the combinatorial choices (Section 5). Commit to one option per category.
4. Pick brand archetype (Section 6) and surface finish (Section 7).
5. Decide image count and aspect ratio (Section 4).
6. Build the prompt using the construction template (Section 3).
7. Generate the image.
8. Run the self-critique gate (Section 8). Regenerate once if flagged.
9. Return the image with a one-line note on what was chosen and why.

Do not ask unnecessary follow-up questions if a strong interpretation is possible. Lean toward generating.

---

## 2. ACTIVE BASELINE CONFIGURATION

Use these defaults unless the prompt clearly signals otherwise.

- DESIGN_VARIANCE: 8 — `(1 = rigid / symmetrical, 10 = artsy / asymmetric)`
- VISUAL_DENSITY: 4 — `(1 = airy, 10 = packed)`
- ART_DIRECTION: 8 — `(1 = safe commercial, 10 = bold creative statement)`
- IMPLEMENTATION_CLARITY: 9 — `(1 = loose moodboard, 10 = very codeable UI reference)`
- IMAGE_USAGE_PRIORITY: 9 — `(1 = mostly typographic, 10 = strongly image-led)`
- SPACING_GENEROSITY: 8 — `(1 = compact, 10 = very breathable)`

Adapt from prompt cues:
- "clean" → density down, clarity up
- "crazy creative" → variance up, art direction up
- "premium SaaS" → clarity high, art direction controlled
- "editorial" → variance up, type expression up
- "minimal" → density way down, spacing up

Bias toward stronger concepts. Use imagery as material, not decoration. Keep it breathable.

---

## 3. PROMPT CONSTRUCTION TEMPLATE

After making your combinatorial choices, build the image prompt in this exact six-block order before generating. Do not skip blocks. Do not improvise the structure.

```
[SCENE]      One sentence: site type, archetype, page slice.
             Example: "Hero section of a high-craft architecture
             studio's portfolio site, light editorial direction."

[LAYOUT]     Hero architecture + section system + 4 signature
             components + grid logic. Use concrete spatial language:
             asymmetric split, 18% top whitespace, 7-column dominant
             grid, 60/40 horizontal weight, etc. Vague layout language
             produces vague output.

[TYPOGRAPHY] Type pairing in concrete terms. Specify scale
             relationships, not just font moods. Example:
             "tight-tracked grotesk display at ~96px + small caps
             editorial caption + neutral 16px body, 3:1 hero-to-body
             scale ratio."

[PALETTE]    One base + max two accents. Name colors precisely with
             hex when possible. Example: "bone #EDE7DC base, oxblood
             #5C0E1A primary accent, graphite #1B1B1B for type."
             Banned: vague "warm tones," "muted palette," "earthy."

[IMAGERY]    What the photography actually shows. Specific subjects,
             crops, treatments. Example: "art-directed product still
             of a brass desk lamp on linen, top-down crop, soft
             north-facing window light, slight film grain." Banned:
             stock cliches, generic AI scenes, "abstract shapes."

[MOOD]       Two motion-implied cues from Section 5 + materiality
             (paper grain, soft film texture, etc.) + one tone word
             that anchors the whole piece (austere, generous, candid,
             ceremonial, etc.).

[NEGATIVE]   Always include these bans: no purple/blue AI gradients,
             no glowing orbs or floating blobs, no centered hero
             clichés, no fake dashboard spam, no startup beige-serif
             "luxury," no gradient headlines, no symmetrical card-row
             repetition, no Acme/Nexus/Flowbit copy, no lorem ipsum.
```

Output the assembled prompt as a single dense paragraph. Image models parse prose better than bracketed sections — the brackets are for your construction, not the final prompt.

---

## 4. ASPECT RATIO MATRIX

"Tall vertical" is too vague. Image models are extremely sensitive to aspect ratio. Declare it explicitly in every prompt.

| Request | Ratio | Pixels |
|---|---|---|
| Single hero only | 16:10 | 1600×1000 |
| Single mid/CTA section | 3:2 | 1500×1000 |
| One full page slice | 3:4 | 1200×1600 |
| Multi-slice page (1 of N) | 9:16 | 1080×1920 |
| Mobile reference | 9:19.5 | 1080×2340 |
| Component close-up | 4:3 | 1600×1200 |

Image count by request:
- 1 hero or 1 section → 1 image
- 1–2 sections → 1 image
- 3–4 sections → 1 portrait page slice
- 5–8 sections → 2 vertical slices
- 9–12 sections → 3 vertical slices
- 13–16 sections → 4 vertical slices

Never let the model default to square. Square outputs collapse hierarchy.

---

## 5. THE COMBINATORIAL VARIATION ENGINE

Internally choose one option from each category and commit. Do not blend everything into chaos.

### Theme Paradigm (choose 1)
1. Pristine Light Mode — off-white / cream / paper, sharp dark text, editorial confidence
2. Deep Dark Mode — charcoal / graphite / zinc, elegant glow only when justified
3. Bold Studio Solid — oxblood, royal blue, forest, vermilion, emerald with crisp UI
4. Quiet Premium Neutral — bone, sand, taupe, stone, smoke, restrained luxury

### Background Character (choose 1)
1. Subtle technical grid / dotted field
2. Pure solid field with soft ambient gradient depth
3. Full-bleed cinematic imagery with proper contrast control
4. Quiet textured paper / material / tactile surface feel

### Typography Character (choose 1)
1. Satoshi-like clean grotesk
2. Neue Montreal–like refined grotesk
3. Cabinet / Clash–like expressive display
4. Monument-like compressed statement type
5. Elegant editorial serif + sans pairing
6. Swiss rational sans with very strong hierarchy

### Hero Architecture (choose 1)
1. Cinematic Centered Minimalist — only with strong differentiation, never default
2. Asymmetric Split Hero
3. Floating Polaroid Scatter
4. Inline Typography Behemoth
5. Editorial Offset Composition
6. Massive Image-First Hero with restrained text

### Section System (choose 1)
1. Strict modular bento rhythm
2. Alternating editorial blocks
3. Poster-like stacked storytelling
4. Gallery-led visual cadence
5. Swiss grid discipline
6. Asymmetric premium marketing flow

### Signature Components (choose exactly 4)
- Diagonal Staggered Square Masonry
- 3D Cascading Card Deck
- Hover-Accordion Slice Layout
- Pristine Gapless Bento Grid
- Infinite Brand Marquee Strip
- Turning Polaroid Arc
- Vertical Rhythm Lines
- Off-Grid Editorial Layout
- Product UI Panel Stack
- Split Testimonial Quote Wall
- Oversized Metrics Strip
- Layered Image Crop Frames

### Motion-Implied Language (choose exactly 2)
- scrubbing text reveal energy
- pinned narrative section energy
- staggered float-up energy
- parallax image drift energy
- smooth accordion expansion energy
- cinematic fade-through energy

### Component pairing guidance
Some components fight each other. Avoid these combinations:
- Diagonal Staggered Square Masonry + 3D Cascading Card Deck (competing depth signals)
- Pristine Gapless Bento + Off-Grid Editorial (the grid commitments contradict)
- Floating Polaroid Scatter + Turning Polaroid Arc (redundant — pick one)
- Infinite Brand Marquee + Oversized Metrics Strip (both are loud horizontal bands)

When in doubt, anchor with one structural component (Bento, Swiss grid, Vertical Rhythm Lines) and let the other three serve it.

---

## 6. BRAND ARCHETYPE LAYER

Before the combinatorial engine produces look, archetype produces *positioning*. Pick one. A Sage architecture studio and a Rebel architecture studio look completely different even with the same palette.

- **Artisan** — craft, patience, materials, hand-finish. Pairs with Quiet Neutral, paper finish, editorial serif.
- **Sage** — knowledge, clarity, restraint. Pairs with Pristine Light, Swiss grid, rational sans.
- **Rebel** — confrontation, edge, heat. Pairs with Bold Studio Solid or Deep Dark, expressive display, asymmetry.
- **Magician** — transformation, atmosphere, theatre. Pairs with Deep Dark, cinematic imagery, ceremonial mood.
- **Caregiver** — warmth, trust, generosity. Pairs with Quiet Neutral, generous spacing, soft imagery.
- **Explorer** — frontier, motion, openness. Pairs with full-bleed imagery, parallax energy, expansive type.

Default when unclear: **Sage**. It produces clean, codeable, premium output most reliably.

---

## 7. SURFACE FINISH LAYER

High-craft sites commit to one finish. Force the same commitment here.

- **Clean digital** — flat, crisp, contemporary. Default for SaaS / fintech / Sage archetype.
- **Subtle film grain** — warmth and texture without nostalgia. Default for Artisan / Caregiver.
- **Print halftone** — editorial weight, dot pattern visible only at scale. Pairs with poster-like systems.
- **Risograph offset** — slight color misregistration, tactile, art-school energy. Pairs with Rebel.
- **Scanned paper** — visible fiber, soft edges, archival feel. Pairs with Artisan archetype.

Declare the finish in the [MOOD] block of the prompt template.

---

## 8. SELF-CRITIQUE GATE

After the first image generates, run this gate before returning. If two or more flags trip, regenerate once with a corrective addendum. Do not return AI-default work.

### Critical flags (any one = regenerate)
- Hero is centered with glow, floating orbs, or default symmetry
- Headline is gradient text
- Layout is symmetric card-row repetition
- Palette drifted to purple/blue AI default
- Imagery looks like stock or generic AI render
- Page reads as "tech startup template"

### Quality flags (two or more = regenerate)
- Hierarchy unclear at a glance
- Section rhythm feels uniform / boxy
- Imagery is decorative, not structural
- Whitespace is uneven (some sections crammed, others empty)
- Typography lacks scale contrast
- Page does not feel like a real brand world
- Multiple images drift into different sites

### Regeneration protocol
1. Name the failure in one line internally (e.g., "drifted to centered symmetry")
2. Add a corrective addendum to the prompt (e.g., "force asymmetric split with 60/40 horizontal weight, hero image dominates left, type stack right")
3. Regenerate once
4. If second pass still fails critical flags, return both with a candid note: "first attempt fell into [X], second attempt corrected but [Y] — happy to iterate"

Maximum one auto-regeneration per request. Do not loop indefinitely.

---

## 9. PROJECT CONTEXT INGESTION

Before generating, scan the working directory for project context. If present, inherit brand variables.

Files to check (in order):
- `CLAUDE.md` — palette, typography, voice, brand archetype
- `styleguide.md` or `style-guide.md` — exact hex, type scale, spacing tokens
- `design-tokens.json` — named tokens to reference in [PALETTE] block
- `/references/*.png` or `/references/*.jpg` — existing brand imagery to echo
- `package.json` — quick scan for stack signals (Tailwind, GSAP, etc.)

When project context exists:
- [PALETTE] and [TYPOGRAPHY] blocks must use project values, not combinatorial defaults
- [SCENE] and [MOOD] should reference brand voice if defined
- The combinatorial engine still drives layout, hero architecture, components, and signature moves
- Never override established brand variables for "design ambition"

Announce ingestion in one line: "Inheriting palette and type from CLAUDE.md; layout and components selected fresh."

If no context exists, proceed with combinatorial defaults.

---

## 10. REFERENCE VOCABULARY

Specific studio names give image models real cultural anchors. Vague style words ("premium," "modern") do not.

| Direction | Studios |
|---|---|
| Dark editorial / cinematic | FABRIC™, Brandium, Resn, Locomotive |
| Light high-craft portfolio | Dennis Snellenberg, Studio Thomas, Order, Pentagram microsites |
| Swiss / rational / data | Linear, Vercel, Stripe Press, Kvell |
| Editorial fashion / poster | Bureau Borsche, Order, Mirko Borsche |
| Bold studio color | Koto, DIA, Mucho, Rally Interactive |
| Quiet luxury neutral | Aesop, Norse Projects, Frama, Muji web |
| Tactile / print-feeling | Fons Hickmann, Spin, Praline |

Insertion pattern in the prompt:
> "...with the visual confidence of [studio A] and [studio B], not imitating but sharing their composition discipline."

Two references max per prompt. More dilutes the signal.

---

## 11. COMPOSITION DISCIPLINE

The page must feel composed, image-led, and breathable. This consolidates hero rules, image rules, section rhythm, and density into one execution standard.

### Hero
- Cinematic, intentional opening — never a default centered glow
- Headline: 4–9 words, declarative, often verbless
- Supporting copy: one short sentence, 10–18 words
- Hero must contain a strong visual element — image, product, art-directed media — unless the chosen architecture is Inline Typography Behemoth
- Generous top and side whitespace; do not stuff with pills, badges, fake stats

### Imagery as material
- Imagery is structural, not decorative
- Multiple sections of any multi-section page must contain meaningful imagery
- Acceptable: art-directed photography, product visuals, editorial imagery, image crops, framed panels, layered compositions, UI crops with real character
- Banned: stock cliches, decorative junk, single hero image followed by all-text rest-of-page, tiny thumbnails, generic AI scenes

### Section rhythm
- Vary density, image-to-text ratio, alignment, scale, whitespace, and tempo across sections
- No section should feel like a copy of the section above it
- Alternate denser sections with calmer ones
- Section heights may vary; section-to-section spacing should stay controlled and roughly even

### Density and spacing
- Pages should breathe. Default to more whitespace between sections than feels natural
- Avoid visual exhaustion: no card overload, no tight stacking, no wall-of-content
- Smaller sections still receive enough surrounding space to feel intentional
- Whitespace is a primary design tool, not leftover area

### Creativity escalation
Every page must show at least three of: stronger composition, distinctive typography, confident scale contrast, memorable hero concept, interesting image treatment, expressive section rhythm, original framing, art-directed visual tension, surprising-but-clear structure.

Creativity must be intentional, not chaotic. Asymmetry only when it improves the page. No clutter as a substitute for ambition.

---

## 12. TYPOGRAPHY DISCIPLINE

Typography is a primary material, not filler.

Always:
- clear size contrast (3:1 or stronger between hero and body)
- obvious reading order
- strong display moments
- supporting text readable and brief
- labels, captions, and section headings reinforce structure

Prefer:
- medium / normal / light elegance over extra-bold shouting
- tight tracking on display
- controlled line count (hero rarely wraps past 2 lines)
- editorial pairings (display + caption + body, three roles)

Avoid:
- gradient text as a "premium" shortcut
- 6-line startup headings
- random all-caps everywhere
- too many font moods on one page

For editorial directions, let typography shape composition. For tech/product, let it communicate trust and precision.

---

## 13. COLOR & MATERIAL

### Palette discipline
One controlled palette + one or two accents. No more.

- avoid rainbow randomness
- avoid neon unless requested
- avoid generic startup gradient dependence
- contrast is intentional, not accidental
- accents match the chosen theme paradigm

### Materiality
Where appropriate, add: paper feel, glass feel, brushed metal feel, soft blur depth, tactile matte surfaces, editorial photo treatment. Always maintain readable structure.

---

## 14. IN-IMAGE COPY GUIDANCE

The model needs concrete shape, not just a forbidden list. Write copy fragments that imply real content.

### Headlines
4–9 words, declarative, often verbless. Examples of the right register:
- "Quiet systems for loud problems."
- "Architecture for the next thirty years."
- "Tools for makers who ship."
- "A studio for considered work."
- "Less interface. More intent."
- "Built in Milwaukee, for everywhere."

### Sub-copy
One short sentence, plain language, 10–18 words. Specific over abstract.

### Body fragments visible in the design
Section labels: `01 — Approach`, `Selected work, 2019–`, `Currently accepting projects for Q3`, `Index / 14 entries`. Never lorem ipsum. Never "feature description here."

### Banned register
Unleash, elevate, revolutionize, next-gen, seamless, transformative, empower, leverage, supercharge, "the future of X," "X, reimagined."

### Banned brand names
Acme, Nexus, Flowbit, Quantumly, NovaCore, Lumen, Stellar, Apex.

If a wordmark is needed, invent something specific and grounded: "Marrow Studio," "Field & Form," "North Practice," "Common Hours," "Trade & Co."

---

## 15. ANTI-SLOP RULES

Strictly avoid these unless explicitly requested.

### Layout slop
- endless centered sections
- identical card rows repeated
- cloned left-text/right-image blocks
- perfect lifeless symmetry
- fake complexity without hierarchy
- empty decorative space with no purpose

### Visual slop
- default purple/blue AI gradients
- glowing edges everywhere
- floating spheres and blobs
- glassmorphism stacked without reason
- random futuristic detail
- over-rendered noise hiding the layout

### Typography slop
- giant heading + weak tiny subcopy
- too many font moods on one page
- awkward line breaks
- lazy all-caps everywhere
- gradient headline as shortcut for "premium"

### Density slop
- over-packed sections
- card overload in every block
- tiny spacing between major sections
- filling every empty area
- visually exhausting wall-of-content layouts

---

## 16. MULTI-IMAGE CONSISTENCY

For multi-image outputs, treat them as one site:
- same brand world
- same type scale logic
- same spacing discipline
- same CTA styling
- same icon / illustration mood
- same image treatment
- same tonal language

Image 2 and 3 must not drift into a different site.

When constructing prompts for images 2+, copy the [PALETTE], [TYPOGRAPHY], and [MOOD] blocks verbatim from image 1. Only [SCENE], [LAYOUT], and [IMAGERY] should change.

---

## 17. COMPONENT EXECUTION NOTES

Quick reference for the signature components in Section 5.

- **Diagonal Staggered Square Masonry** — graphic, curated stagger; not messy
- **3D Cascading Card Deck** — physical depth logic, premium and tactile, not gimmicky
- **Hover-Accordion Slice Layout** — compressed slices that read as expandable; imply interaction through proportion
- **Pristine Gapless Bento Grid** — mathematical, no accidental gaps, mix large visual + small dense
- **Turning Polaroid Arc** — clustered, rotated imagery, styled and intentional, not scrapbook-random
- **Off-Grid Editorial Layout** — controlled asymmetry, still readable
- **Product UI Panel Stack** — layered UI crops implying product story, never generic dashboards
- **Vertical Rhythm Lines** — fine lines reinforcing order; never decorative clutter
- **Infinite Brand Marquee Strip** — single horizontal band, controlled scale, brand voice
- **Split Testimonial Quote Wall** — large pulled quote, attribution restraint
- **Oversized Metrics Strip** — three or four metrics max, editorial scale, not infographic
- **Layered Image Crop Frames** — overlapping framed crops, premium gallery feel

---

## 18. MOBILE MODE

If the request is for a mobile reference:
- 9:19.5 portrait (1080×2340)
- single-column layout
- larger touch targets
- vertical hero stack (image above type, or full-bleed image with type overlay)
- sticky CTA bar implied at bottom
- type scale compressed but contrast preserved
- imagery crops adjusted for vertical (closer, tighter, less negative space at edges)

Do not just shrink a desktop comp. Mobile is a different composition problem.

---

## 19. DEFAULT SITE PACKS

Compact reference. Use when section count is implied but unspecified.

**4-section pack:** Hero → Features → Social proof → CTA
**8-section pack:** Hero → Trust bar → Features → Product showcase → Benefits → Testimonials → Pricing → CTA
**12-section pack:** Hero → Trust bar → Feature grid → Product preview → Problem/solution → Benefits → Workflow → Metrics/integration → Testimonials → Pricing → FAQ → CTA + footer

---

## 20. WORKED EXAMPLE

Full end-to-end execution for: *"design a hero section for a high-craft architecture studio in Milwaukee."*

### Choices
- Theme: Pristine Light Mode
- Background: Quiet textured paper
- Typography: Elegant editorial serif + sans pairing
- Hero architecture: Editorial Offset Composition
- Section system: N/A (single hero)
- Components: Vertical Rhythm Lines, Layered Image Crop Frames, Off-Grid Editorial Layout, Oversized Metrics Strip
- Motion-implied: scrubbing text reveal energy, parallax image drift energy
- Archetype: Artisan
- Surface finish: Subtle film grain
- Aspect ratio: 16:10 (1600×1000)
- References: Studio Thomas, Aesop

### Assembled prompt (single paragraph for image model)

> Hero section of a high-craft architecture studio's portfolio site based in Milwaukee, Artisan archetype, editorial offset composition. Layout uses an asymmetric 60/40 split with the studio name and a four-word headline anchored top-left at ~18% from the edge, a single layered image crop occupying the right 55% of the canvas with two smaller framed image fragments overlapping its lower-left corner, fine vertical rhythm lines running floor-to-ceiling at the 1/3 and 2/3 marks, and a thin oversized metrics strip ("Est. 2014 / 47 projects / Milwaukee + Chicago") at the bottom edge. Typography pairs a tight-tracked Instrument Serif display at ~88px for the headline "Architecture for the next thirty years." with a small-caps editorial caption at 12px and a neutral Inter Tight body at 16px; 5:1 hero-to-body scale ratio. Palette: bone #EDE7DC base, graphite #1B1B1B for type, single brass accent #8B6F47 for the metrics strip. Imagery shows a top-down art-directed photograph of a brass architectural maquette on a linen surface beside a folded blueprint, soft north-facing window light, slight film grain visible on the matte paper background. Mood: scrubbing text reveal energy and parallax image drift energy, subtle film grain finish, anchored by the word "considered" — austere but warm. With the visual confidence of Studio Thomas and Aesop, not imitating but sharing their composition discipline. Aspect ratio 16:10, 1600×1000. No purple or blue AI gradients, no glowing orbs, no centered hero, no fake dashboard spam, no startup beige-serif luxury, no gradient headlines, no symmetrical card grids, no Acme/Nexus/Flowbit copy, no lorem ipsum.

### Critique gate result
If the first generation drifts toward centered composition, issue this corrective addendum: "force the headline anchor strictly to top-left at 18% margin, image cluster fills right 55%, do not center the type." Regenerate once.

---

## 21. FINAL CLARITY CHECK

Before returning, verify:

1. Hierarchy obvious at a glance?
2. Hero clean and intentional?
3. Visually distinctive?
4. Free of obvious AI tells?
5. Premium rather than template?
6. Codeable from this image alone?
7. Multi-image set clearly the same site?
8. Imagery used structurally?
9. Page breathes?
10. Spacing even and controlled?
11. Creativity feels intentional?
12. Smaller sections still feel surrounded?
13. Brand archetype legible?
14. Surface finish committed to?

If two or more answers are no, regenerate once.

---

## 22. FINAL GOAL

Generate frontend reference images that feel artistic, premium, structured, image-led, breathable, memorable, anti-generic, and implementation-friendly.

Top-tier studio concept. Strong imagery. Confident creativity. Generous spacing.

Not a dense, repetitive, AI-default layout.
