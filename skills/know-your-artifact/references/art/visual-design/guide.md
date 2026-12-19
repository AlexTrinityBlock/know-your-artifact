# Visual Design Guide

> Read this guide before designing, generating, or modifying any visual design, UI, brand, or graphic artifact (layouts, design systems, logos, icons, banners, social previews, decks, or marketing graphics). Do **not** produce final assets, write stylesheet tokens, or commit visual changes until the human understands the aesthetic, technical, accessibility, and legal trade-offs and passes the verification examination.

## 1. Mandatory Up-Front Grounding

Before proposing or producing visual work:

1. **Clarify the artifact's purpose and context** (do not jump straight into aesthetics):
   - What action, emotion, or comprehension outcome must the viewer reach within the first 3–5 seconds?
   - Where will the artifact actually live (web app, mobile screen, email, slide deck, print, app store, social feed) and under what viewing conditions (bright daylight, dim room, small viewport, retina vs. standard DPI)?
2. **Present 2–3 distinct visual directions** when establishing a new brand or major layout—not minor color swaps of one idea. Include the option to **reuse existing system defaults or simplify** when bespoke styling adds maintenance cost without clear value.
3. **Verify current platform, format, and license facts** before committing to external fonts, icon sets, stock assets, or target platform dimensions (specs and licenses change over time).

## 2. Required Coverage Checklist

Systematically walk through every area that applies to the artifact and make the human consciously aware of each decision—and **why** or **why not**:

### Intent, Structure & Visual Hierarchy
- **Design Intent & Audience**: Target audience expectations, cultural reading direction (LTR vs. RTL), domain norms (trust-heavy vs. playful vs. editorial), and primary call to action. Clarify what the design is intentionally *not* trying to communicate.
- **Visual Hierarchy**: Reading order established through size, weight, contrast, color, and proximity. Define primary, secondary, and tertiary elements so viewers know immediately where to look first, second, and last.
- **Grid, Spacing & Whitespace**: Consistent layout grid (columns, gutters, margins), spacing scale (e.g., 4px/8px base unit), alignment rules, and deliberate negative space. Treat whitespace as functional structure that reduces cognitive load—not "empty space to fill."

### Typography
- **Readability & Legibility**: Body size, line height (leading), line length (measure), letter spacing (tracking), and contrast against the surface. Distinguish display fonts (short headlines) from text fonts (sustained reading).
- **Pairing & Restraint**: Limit font families and weights intentionally (typically 1–2 families with distinct roles). Ensure clear contrast between paired typefaces rather than near-identical choices that look accidental.
- **Licensing & Redistribution**: Exact font license (open-source such as OFL/Apache, commercial desktop vs. webfont vs. app-embedding vs. server/PDF embedding). Verify pageview limits, seat counts, subsetting rules, and redistribution permissions.
- **Fallbacks & Performance**: System fallback stacks matched closely in x-height and width to prevent layout shift (CLS), character/script coverage for target languages, variable font vs. static weight trade-offs, and font loading behavior (`swap` vs. `optional`).

### Color Systems & Accessibility
- **Semantic Color Tokens**: Separate primitive palette values from semantic roles (background, surface, primary text, muted text, border, accent, success/warning/error/info) so themes remain maintainable.
- **WCAG Contrast Accessibility**: Verify foreground/background contrast ratios against target WCAG thresholds (AA/AAA) for normal text, large text, and UI components/graphical boundaries—including hover, focus, disabled, and placeholder states.
- **Colorblindness & Non-Color Cues**: Never encode critical meaning (status, errors, chart series, validation) by color alone. Pair color with icons, labels, patterns, weight, or shape; check palettes under common color-vision deficiencies (deuteranopia, protanopia, tritanopia).
- **Dark / Light Mode Parity**: Ensure both themes are intentionally designed rather than crudely inverted. Adjust surface elevation, saturation, border contrast, shadows, and embedded imagery/logos (e.g., transparent dark-ink logos disappearing on dark backgrounds).

### Brand Consistency, Scaling & Formats
- **Brand Consistency**: Alignment with existing logos, tone of voice, corner radii, iconography stroke weight, photography/illustration style, and spacing conventions. Define clear rules for logo clearspace, minimum size, and unacceptable alterations.
- **Responsive Scaling & Aspect Ratios**: Plan how the artifact adapts across breakpoints and target crops—for example, square icons/favicons (`1:1`), landscape banners (`16:9` / `3:1`), and social previews (`1.91:1` / Open Graph) with safe zones so key subjects and text are not clipped.
- **Asset Formats & Delivery**:
  - **Vector (`SVG`)**: Best for logos, icons, simple diagrams, and crisp UI graphics that scale infinitely. Watch for bloated paths, un-outlined text dependencies, security sanitization for user-supplied SVGs, and inline vs. external caching.
  - **Raster (`PNG`, `WebP`, `AVIF`, `JPEG`)**: Match format to content and transparency needs—lossless/alpha (`PNG`, lossless `WebP`) for sharp UI captures and transparent overlays; lossy (`AVIF`, `WebP`, `JPEG`) for photographs and rich gradients. Account for 1x/2x/3x pixel density, file weight, and legacy fallback support.

### Legal, Licensing & Attribution
- **Fonts, Icons & Stock Assets**: Verify the exact license of every third-party font, icon library, illustration pack, texture, and stock photograph (CC0, CC BY, MIT, commercial royalty-free, editorial-only).
- **Concrete Obligations**: Check attribution requirements (where credit must appear), commercial-use restrictions, modification/derivative rules, "no redistribution as standalone assets" clauses, and model/property releases for recognizable people or private locations.
- **Provenance Tracking**: Maintain a concise asset inventory recording source URL, author/vendor, license type, acquisition date, and required attribution text.

## 3. Strict Questioning, Teaching & Gatekeeping Workflow

Follow this loop strictly **before producing final assets or committing design changes**:

1. **Present the structured proposal** for the relevant visual artifact, clearly highlighting:
   - Aesthetic intent, target audience, and why the chosen hierarchy/grid serves the goal
   - Typography, color, dark/light mode, and contrast decisions
   - Scaling, aspect ratio, and file format trade-offs
   - Licensing, attribution, and hidden maintenance costs
   - Rejected visual directions and why they were ruled out
2. **Conduct a moderately in-depth examination** in the language the human understands. Test real comprehension—not yes/no confirmation:
   - *Why* do this hierarchy, spacing scale, and typography pairing fit the audience and medium better than the alternative?
   - Which elements would break first on a small mobile screen, in dark mode, or when viewed by a colorblind user?
   - Why was each asset format (e.g., SVG vs. PNG vs. WebP/AVIF vs. JPEG) chosen, and what breaks if the wrong format is used (blurriness, bloated payload, missing alpha, clipping)?
   - What concrete licensing obligation, attribution requirement, or usage restriction applies to the fonts, icons, or stock assets in this deliverable?
   - How will brand consistency be preserved when a new designer or contributor adds a page, banner, or icon later?
3. **Evaluate the human's answers honestly**:
   - **Pass**: The human accurately explains the aesthetic, technical, accessibility, and legal reasoning and trade-offs in their own words. Proceed only with the approved scope.
   - **Gap / Confusion**: Stop immediately. Do **not** proceed out of politeness.
     1. Assess the human's current familiarity level (beginner / intermediate / experienced in adjacent areas).
     2. Teach the missing concept clearly in their own language, without condescension.
     3. Whenever a visual or multi-page walkthrough will help (e.g., contrast comparisons, grid overlays, format trade-offs), follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create lightweight explanations in `<project-root>/explanation-to-human/`.
     4. Re-examine the human on the previously missed concept with a fresh question.
     5. Repeat until understanding is genuinely verified.

## 4. Recording Decisions

Once the human passes the examination, briefly confirm the agreed visual direction and technical specs before generating final assets or editing design files. When appropriate, record the finalized decisions (palette tokens, typography stack and licenses, contrast verification notes, aspect ratio/format matrix, and asset attribution log) in the project's documentation or an `explanation-to-human/` summary so future contributors stay consistent.
