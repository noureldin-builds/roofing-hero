# Roofing hero v2 — what I studied, and what I took from it

Studied live, not from memory. Each line below is a number or a pattern I read in the
site's own CSS or saw on the rendered page.

## 1. Klindworth Roofing (klindworthroofing.com, Awwwards Honorable Mention, Apr 2024)

The only genuinely high-design roofing site I found in the category. Rendered at 1280x720.

- Palette read from the page: `#24262b` (near-black), `#ac9376` (warm taupe/bone), `#000000`.
  Two colours plus photography. No blue, no red "emergency" accent, no gradient.
- Display type is uppercase and set very tight, and the *license number* sits above it as
  a small tracked-out eyebrow (`LICENSE # 03-0636`). The trust credential is a typographic
  element, not a badge.
- H1 is short and declarative: "ROOFING & REPAIRS". The long sentence is pushed into the
  subhead. Category norm is the opposite (keyword-stuffed H1) — this is the differentiator.
- The hero image is masked with a diagonal cut, not a rectangle. The mask does the
  "premium" work; the photo underneath is ordinary.
- Phone number lives in the top-right corner as a plain text link with an arrow, not a button.

Taken: bone field + near-black ink, one warm metal accent, license number as the eyebrow,
masked media instead of a full-bleed video background, phone as quiet text.

## 2. Ramp (ramp.com) — CSS read

- `cubic-bezier(.16, 1, .3, 1)` appears 29 times. One easing curve for the whole site.
  Second most common: `cubic-bezier(.4, 0, .2, 1)` for small UI state changes.
- Hero size ramp: `clamp(36px, 4.6vw, 60px)`. Section headings `clamp(28px, 3vw, 36px)`.
- Letter-spacing: `-.03em` on display, `-.01em` on body, `0` on small caps.
- Weight 600 dominates (137 uses), 400 only 15. Nothing is 700.
- Line-height at display: `1` to `1.05`. Body: `1.4`.

Taken: a single expo-out curve for every entrance, `-.03em` tracking on the display line,
weight 500-600 instead of 700, line-height under 1 on the headline.

## 3. Vercel (vercel.com) — CSS read

- Display ramps go far past where most sites stop: `clamp(36px, 8cqw, 120px)`,
  `clamp(52px, 7.7cqw, 104px)`. The headline is allowed to be the loudest object on the page.
- Tracking is *sized*, not fixed: `-2.88px` at display, `-.96px` around 48px, `-.32px` at 20px.
  That is roughly `-0.03em` at 100px, `-0.02em` at 48px, `-0.015em` at 20px.
- Weights are 550 and 450, not 400/700. Variable-font weights between the round numbers.
- Easings: `cubic-bezier(.16,1,.3,1)`, `cubic-bezier(.32,.72,0,1)`, `cubic-bezier(.4,0,.2,1)`.
- Spacing tokens on the page: 12 / 24 / 32 / 40 / 48 px.

Taken: headline up to ~110px on a 1440 desktop, tracking that tightens as the size grows,
weight 500 on a variable font.

## 4. Family (family.co) — CSS read

- Negative tracking per size: `-0.09px` at small, `-0.22px` at 17px, `-0.44px` at 22px,
  `-1.35px` at 44px. Same rule as Vercel: the bigger the type, the tighter the tracking.
- One easing: `cubic-bezier(0.19, 1, 0.22, 1)`. Same family of curve as the others.
- Body size 15-17px, not 16px everywhere. Small labels sit at 13px.

Taken: body 15.5-18.5px, meta labels at 10-11px with `+.15em` tracking.

## What that turned into (v2 tokens)

| Token | Value | Source |
|---|---|---|
| Display size | `clamp(2.65rem, 7.1vw, 6.9rem)` = 42 → 110px | Vercel / Ramp ramps |
| Display tracking | `-.037em` | Ramp -.03em, Vercel -2.88px @ 104px |
| Display leading | `.93` | Ramp 1.0-1.05, tightened further for a 3-line headline |
| Weight | 500 (variable 100-900) | Vercel 550/450, Ramp 600 |
| Subhead | `clamp(15.5px, 1.15vw, 18.5px)`, `1.52`, max 44ch | Family 15-17px |
| Meta / eyebrow | 10.5px, `+.17em`, uppercase | Klindworth license line |
| Spacing rhythm | 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 | Ramp 12/24/32/40/48 |
| Easing | `cubic-bezier(.16, 1, .3, 1)` everywhere | Ramp x29, Vercel, Family |
| Entrance | mask lines, 1150ms, 110ms stagger, nothing under 400ms | Ramp/Vercel motion feel |
| Hover | 420ms on the curve, 3px arrow shift |  |
| Grid | 12 col, `clamp(16px,1.7vw,28px)` gutter, 64px page margin |  |

## Motion with intent (what runs, and why)

1. Headline reveals as three masked lines, bottom-up, 110ms apart. The eye is walked down
   the sentence in the order it should be read.
2. The media panel unmasks from the bottom over 1500ms, after the first two lines have
   landed — the type arrives first, the photograph confirms it.
3. The testimonial rule draws left-to-right at 980ms, then the quote fades in. It reads as
   an annotation to the picture, not an interruption.
4. Continuous: the video drifts `scale(1) -> scale(1.07)` over 34s, so the frame is never
   dead; a 6% scroll parallax on the panel; a slow "drip" on the scroll cue.
5. `prefers-reduced-motion`: all of it off, video paused on the poster.

## Composition decisions

- The video is not a background. It is a masked panel occupying columns 7-12 and bleeding
  to the right edge, with a roof-pitch angle cut across its top edge. A full-bleed video
  hero is what makes stock footage read as stock; a cropped, graded, masked panel reads as
  art direction.
- Grade: `saturate(.42) contrast(1.22) brightness(.62) sepia(.16) hue-rotate(-8deg)` plus a
  warm radial in the top-right corner and a heavy bottom scrim. The clip is played at half
  speed so the rain streaks instead of flickering.
- Testimonial is inside the panel's scrim: a hairline, a serif italic quote, a tracked
  attribution. No card, no glass, no border.
- Trust row is three tabular facts separated by hairlines. No stars, no badge graphics.
- One bright thing on the page: the copper dot on the eyebrow. Everything else is ink on bone.

---

# v3 — the full page, not just the hero

## Structure: CXL's landing-page model

Read live on 15 Dec 2026:
- cxl.com/blog/how-to-build-a-high-converting-landing-page/ — the section table
  (headline → subhead → offer visual → CTA and terms → benefits → proof →
  objections → final CTA), "give each section one job", the form-prominence rule,
  and the ABCD review.
- cxl.com/blog/landing-page-optimization/ — message match ("the headline repeats the
  promise of the ad or email that brought the visitor"), one page one goal, proof
  near the claim, form friction.
- cxl.com/blog/landing-page-infrastructure/ — messaging before anything else.

Order used here: nav → hero (headline, subhead, offer visual, CTA + terms, form) →
credential strip → mechanism (benefits) → who you're hiring → services → proof →
guarantee → objections → final CTA with the form repeated → footer.

One deliberate deviation from CXL: the page keeps a nav, because the brief asked for
one. Every link in it is an in-page anchor; there are no exits, so the attention
ratio stays at one action (book the inspection).

## Offer: $100M Offers

- Value equation: dream outcome (a roof you stop thinking about), perceived
  likelihood (the Water Map, proof, the guarantee), time delay (30 minutes, same day,
  one week), effort (they climb, photograph and document; the owner approves).
- Named mechanism: "The Water Map" — the written, photographed page that every
  inspection produces.
- Guarantee: the price on the scope is the price on the invoice, and a free
  inspection if the leak can't be found.
- Scarcity: six inspection slots a week, tied to real capacity, not a countdown.

## Placeholders (all marked in HTML comments)

Northline Roofing, AZ ROC #364-118, (602) 555-0148, 4.9 / 312 reviews, 18 years,
25-year workmanship, 1,900 roofs, both testimonials, every price range. The forms
are demos: they validate and show a success state, and send nothing.

Photography: assets/crew.jpg is a public-domain FEMA photo of a roofing crew
(Oklahoma), graded in CSS. assets/hero.mp4 and hero-poster.jpg are the v2 assets.
