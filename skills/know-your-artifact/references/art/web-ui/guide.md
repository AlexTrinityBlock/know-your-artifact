# Web UI Design Guide (Cited, Researched, Proven)

> Read this guide before designing, generating, or restyling any web or app UI: layouts, navigation, design tokens, color schemes, typography, components, or interaction patterns. All visual values must be consumed through design tokens exposed as CSS custom properties, enforced automatically (§6). Do **not** write stylesheets, tokens, or component code until you have researched current sources, cited every structural decision, and the human has passed the verification examination.

## 1. Core Principles (Conservative by Default)

Every UI produced under this guide must be:

1. **Researched** — grounded in sources searched online **as of the current system date**, not recalled from memory.
2. **Cited** — every main structural decision traces back to a named design system, a well-known color scheme, or a popular open-source project, with a URL.
3. **Proven** — the main architecture follows a battle-tested design system. Do not invent a bespoke navigation paradigm, grid, type scale, or component semantics.
4. **Current** — prefer the **newest stable generation** of a design system and **current design trends** over older ones, as long as every claim is backed by a strict, dated source (§2.2). Newer is better; unsourced is not acceptable.

Innovation is allowed **only inside the extension points the chosen design system provides**, and it must be declared openly (see §7).

## 2. Designs Go Stale — Search From the Current System Date

Design systems are living products. They are renamed, re-versioned, migrated to new technologies, or frozen. Observed examples (as of 2026-12; **re-verify, do not trust this list**):

- Shopify Polaris moved to a unified web-components implementation in 2025; older React-based guidance may be outdated.
- Decathlon Vitamin's current version is in maintenance mode (bug fixes only).
- Uber Base Web announced limited engagement on its public repository.
- Audi UI dropped its Sketch kit in favor of Figma libraries.
- Material, Spectrum, and SLDS have each shipped major new generations (M3, Spectrum 2, SLDS 2).

### 2.1 Search Rules

- **Read the current system date first** and treat it as "today" for every search. Your training data is older than today; assume anything you remember may have changed.
- **Always search online** (delegate to a research subagent when available) for each system's current version, maintenance status, licensing, and the exact page you cite. Include the current year in queries (e.g., `"Fluent 2 navigation pattern <current year>"`), and check each system's official changelog or release notes for anything newer than what you found.
- **Compare every source's date against the system date.** Prefer sources published or updated within the last 12 months. An older source is usable only for stable foundations (e.g., a standard that has not been superseded), and only after confirming that no newer version exists.
- **If web search is unavailable**, say so explicitly to the human, label every citation **"unverified, from model memory"**, and ask the human to confirm the sources before work proceeds.
- **Never cite a deprecated or frozen system as the primary base** without telling the human its status and the migration risk.

### 2.2 Strict Source Rules

Only the following sources may back a design decision, in descending order of authority:

1. **Official design system documentation, changelogs, and release notes** from the owning organization.
2. **Standards and platform authorities**: W3C specifications, WCAG, MDN Web Docs, and browser-support data such as web.dev **Baseline** and Can I use.
3. **Official source code** of the design system or of a popular open-source project, cited by permalink pinned to a tag or commit.
4. **Official engineering or design blogs** of the owning organization, and dated talks by its team members.
5. **Reputable, dated UX research** with published methodology (e.g., Nielsen Norman Group, Baymard Institute), used to support a pattern choice, not to replace a design system.

**Not citeable as a primary source**: undated pages, SEO listicles, AI-generated summaries, third-party aggregators or token scrapers (e.g., community "design system of Brand X" pages), and social media posts without an official origin. They may point you to a primary source; cite that source instead.

Every citation must record: **publisher, title, URL, published or last-updated date, and accessed date (the current system date)**.

### 2.3 Prefer the Newest Generation and Current Trends

- **Default to the newest stable generation** of a design system (e.g., Material 3 over Material 2, Spectrum 2 over Spectrum 1, SLDS 2 over SLDS 1, Fluent 2 over Fluent UI v8) for new work. For an existing codebase, present migration to the newer generation as an option with its cost; do not silently stay on the old one.
- **Current trends are welcome** when strictly sourced: adopted by at least one major design system, or published by a standards authority with browser support confirmed by Baseline or an equivalent dated source. Examples to verify, not to assume: `oklch()` color, container queries, view transitions, variable fonts, dynamic color, and system-preference dark mode.
- **A trend without such a source** is treated as an innovation (§7.2), not as main structure.
- Do not mistake "newest" for "beta": prefer stable releases, and label preview, beta, or release-candidate features as such.

## 3. Reference Design Systems (Including But Not Limited To)

The systems below are vetted starting points. The list is **including but not limited to**: any other well-known design system is acceptable **under the same strict citation rules**.

| Design System | Organization | Official Source (verify current URL) | Typical Fit |
| --- | --- | --- | --- |
| Material Design 3 (Material You) | Google | https://m3.material.io/ | Android and cross-platform apps; dynamic color and tonal palettes |
| Human Interface Guidelines | Apple | https://developer.apple.com/design/human-interface-guidelines/ | iOS, iPadOS, macOS, visionOS apps; web apps that must feel native on Apple platforms |
| Fluent 2 | Microsoft | https://fluent2.microsoft.design/ | Windows and productivity tools |
| Carbon Design System | IBM | https://carbondesignsystem.com/ | Data-dense enterprise products and dashboards |
| Lightning Design System (SLDS / SLDS 2) | Salesforce | https://www.lightningdesignsystem.com/ | CRM-style, record-centric enterprise apps |
| Polaris | Shopify | https://shopify.dev/docs/api/app-home/polaris-web-components | Commerce admin and merchant tools |
| Atlassian Design System | Atlassian | https://atlassian.design/ | Collaboration, issue tracking, work management |
| Spectrum / Spectrum 2 | Adobe | https://spectrum.adobe.com/ · https://s2.spectrum.adobe.com/ | Creative tools with dense panels and toolbars |
| Primer | GitHub | https://primer.style/ | Developer tools and code-centric products |
| Pajamas | GitLab | https://design.gitlab.com/ | DevOps and dense developer workflows |
| Base Web | Uber | https://baseweb.design/ | React web applications (check maintenance status) |
| GOV.UK Design System | UK Government Digital Service | https://design-system.service.gov.uk/ | Public services, forms, plain language, research-backed accessibility |
| Audi UI | Audi | https://www.audi.com/ci/en/guides/user-interface/introduction.html | Premium brand and automotive experiences, dark/light theming |
| Vitamin | Decathlon | https://www.decathlon.design/ · https://github.com/Decathlon/vitamin-design | Retail and consumer e-commerce (check maintenance status) |

### Accepting a System Not on This List

A design system outside the table is acceptable only if **all** of the following hold, and you show the evidence to the human:

- [ ] Maintained and published by a recognizable organization or a widely adopted open-source project.
- [ ] Public documentation that covers foundations (color, layout, typography) **and** components or patterns.
- [ ] Recent activity or an explicit, still-valid stable status, verified online as of the current date.
- [ ] A license or usage terms that permit referencing its structure and patterns for this project.

### Cite Structure, Never Impersonate Brand

Borrow structure, tokens methodology, and patterns. **Never copy a system's brand identity**—logos, proprietary typefaces (e.g., SF Pro is licensed only for Apple-platform UIs; GDS Transport and the Crown are reserved for UK government services), signature brand colors used as a whole, or anything that would make the product look like it belongs to that organization. Verify each system's license and brand-usage terms before adoption.

## 4. Research Procedure

### 4.1 Choose One Primary Base System

1. Identify the product's nature, platform, audience, and density (e.g., consumer mobile app, data-dense admin dashboard, public-service form flow).
2. Pick **one primary base system** whose typical fit matches, using its newest stable generation (§2.3). Optionally name **one secondary system** only to fill a documented gap (e.g., a data-table pattern), and never mix components from two systems on the same screen.
3. Compare 2–3 candidate systems, including **the existing system already in the codebase** if one exists, and state why the others were rejected.

### 4.2 Match a Popular Open-Source Project

If the human's project resembles the nature of a popular project on GitHub (e.g., an admin dashboard, documentation site, chat client, e-commerce storefront, developer portal):

1. **Search GitHub** for projects of the same nature. Rank by real adoption (stars, dependents, recent commits, release cadence) and check the license.
2. **Read the source code**, not just the screenshots: theme and token files, CSS variables, layout shell components, navigation, typography setup, and color definitions.
3. **Cite precisely**: repository URL, file path, and a permalink pinned to a tag or commit hash (e.g., `https://github.com/<org>/<repo>/blob/<commit>/src/theme/tokens.css`).
4. **Recommend it to the human** with what to adopt, which design system that project itself follows, and any license obligations for copied code.

### 4.3 Build the Citation Matrix

For each of the four dimensions, record the source and the exact page or file:

| Dimension | What It Covers | Cite |
| --- | --- | --- |
| **Color** | Palette, semantic roles, light/dark themes, state colors | System color page, color scheme source, or project token file |
| **Structure** | Layout grid, breakpoints, spacing scale, page shell, navigation model, density | System layout/grid/navigation pages |
| **Typography** | Typefaces and license, type scale, line height, weights, fallbacks | System typography page and font license |
| **Patterns** | Components, forms, feedback, empty states, error handling, interaction conventions | System component and pattern pages |

## 5. Color Scheme: Search First, Then Anchor

Do not invent hex values without lineage. Before proposing colors:

1. **Search** for color schemes that match the product's mood and domain.
2. **Anchor every color** to at least one of:
   - **A widely known color scheme or palette** (e.g., the chosen design system's palette, Tailwind CSS default palette, Radix Colors, Open Color, Solarized, Nord, Catppuccin, or a similar established scheme).
   - **The color scheme of a popular project** found in §4.2, cited by file permalink.
   - **CSS Color Module Level 4 named colors** (https://www.w3.org/TR/css-color-4/#named-colors).
3. **Map raw colors to semantic tokens** (background, surface, text, muted text, border, accent, success, warning, error, info) following the base system's token architecture.
4. **Verify contrast and non-color cues** with [`../accessibility/guide.md`](../accessibility/guide.md) in every theme and interaction state.
5. **Record lineage** for each token:

| Token | Value | Source | Adjustment (if any) and Why |
| --- | --- | --- | --- |
| `color.accent` | `#0969da` | Primer primitives, blue-5 (permalink) | None |
| `color.surface` | `oklch(…)` | Radix Colors slate-2 (URL) | Lightened 2% to pass contrast against `color.text-muted` |

## 6. Design Tokens: Strictly Enforced CSS Custom Properties

Every visual value in the UI **must** flow through a design token exposed as a CSS custom property (`var(--…)`). This is a hard rule, not a preference: a hard-coded value is a defect, even when it "looks right."

### 6.1 Token Rules

1. **Single source of truth.** Define tokens in one place, such as a token source in the current Design Tokens Community Group (DTCG) format compiled by Style Dictionary or an equivalent tool, or one hand-written `tokens.css`. Verify the current status of the DTCG format and the build tool as of the system date. Only the token source and its generated output may contain raw values.
2. **Three tiers, consumed from the top only:**
   - **Primitive (reference) tokens**: raw values with lineage from §5, e.g., `--color-blue-500: #0969da;`.
   - **Semantic (system) tokens**: roles that reference primitives, e.g., `--color-text-link: var(--color-blue-500);`.
   - **Component tokens** (optional): per-component slots that reference semantic tokens, e.g., `--button-primary-bg: var(--color-accent-emphasis);`.
   Component styles consume **semantic or component tokens only**, never primitives and never raw values.
3. **Full coverage.** Color, typography (family, size, weight, line height, letter spacing), spacing, sizing, radius, border width, shadow/elevation, motion (duration, easing), opacity, and z-index. Breakpoints come from the base system's documented values; because custom properties cannot be used inside media query conditions, define them as build-time constants (or `@custom-media`, if verified as supported by your toolchain) from the same token source.
4. **Follow the base system's naming.** If the base system publishes CSS variable names (verify current names, e.g., Material's `--md-sys-…`, Carbon's `--cds-…`, Primer's functional variables), adopt them and cite the source. Do not invent a parallel naming scheme.
5. **Themes switch tokens, not components.** Light, dark, high-contrast, and brand themes redefine **semantic tokens only** (e.g., under `:root`, `[data-theme="dark"]`, or `@media (prefers-color-scheme: dark)`). Never theme by overriding component selectors.
6. **Hard-coded values are forbidden in component code**, including:
   - Color literals (`#hex`, `rgb()`, `hsl()`, `oklch()`, named colors) and raw lengths (`px`, `rem`) for spacing, size, or radius.
   - Raw font stacks, raw durations or easing curves, and literal shadows.
   - Inline `style` attributes or CSS-in-JS objects with visual literals.
   - Utility-framework arbitrary values (e.g., Tailwind `bg-[#123456]` or `p-[13px]`).
   Allowed literals: `0`, `none`, `auto`, `inherit`, `initial`, `unset`, `currentColor`, `transparent`, `100%`, and `calc()` expressions that combine tokens.
7. **Utility frameworks read the same tokens.** Configure Tailwind or similar frameworks from the token source so every utility class emits `var(--…)`; do not maintain a second palette in framework config.
8. **A new value means a new token.** Add it to the token source with lineage (§5 table) or an innovation-ledger entry (§7.2). There is no "just this once."

### 6.2 Mandatory Enforcement

A token rule that is not checked automatically will be broken by the next human or AI edit. Research current tools **as of the system date**, present the options, and let the human choose or propose an alternative. At minimum, **one automated check must fail CI on hard-coded values**:

- **Stylesheets**: `stylelint` with `stylelint-declaration-strict-value` (require `var()` for color, spacing, typography, radius, shadow, motion, and z-index properties), plus built-in rules such as `color-no-hex`, `color-named`, and `function-disallowed-list` for component files. Exempt only the token source files.
- **Undefined variables**: a rule or build step that fails on references to unknown custom properties (e.g., stylelint's `no-unknown-custom-properties` where available, or a token-build reference check).
- **JSX / CSS-in-JS / utility classes**: lint rules that forbid inline visual literals and framework arbitrary values.
- **Token build**: the token compiler fails on broken references, and the generated CSS is checked in CI.
- **Themes**: visual regression screenshots per theme catch semantic tokens that were missed.

Illustrative `stylelint` configuration (verify current package and option names before use):

```json
{
  "plugins": ["stylelint-declaration-strict-value"],
  "rules": {
    "scale-unlimited/declaration-strict-value": [
      ["/color$/", "fill", "stroke", "/^background/", "box-shadow", "/^font/", "line-height", "/^gap$/", "/^margin/", "/^padding/", "border-radius", "z-index", "/^transition/", "/^animation/"],
      { "ignoreValues": ["0", "none", "auto", "inherit", "initial", "unset", "currentColor", "transparent", "100%"] }
    ],
    "color-no-hex": true,
    "color-named": "never"
  },
  "overrides": [
    {
      "files": ["src/tokens/**"],
      "rules": {
        "scale-unlimited/declaration-strict-value": null,
        "color-no-hex": null,
        "color-named": null
      }
    }
  ]
}
```

**Exceptions**: an inline lint-disable is allowed only with a written reason in the same line and a matching innovation-ledger entry; reviewers reject any disable without both.

## 7. Citation Contract & Innovation Ledger

When presenting a design to the human, the response **must** contain two explicit sections.

### 7.1 Main Structure Citations (Required)

List every main structural decision with its source:

| Decision | Source System / Project | Exact Page or File (URL) | Published / Updated | Accessed | Adopted As-Is or Adapted |
| --- | --- | --- | --- | --- | --- |
| 12-column grid, 8px spacing base | Carbon 2x Grid | (URL) | (date) | (system date) | As-is |
| Left side navigation with collapsible groups | Atlassian side navigation | (URL) | (date) | (system date) | Adapted: removed nested level 3 |

A main structural decision without a citation is not allowed. If no source exists, either find one or move the decision to the innovation ledger and justify it.

### 7.2 Innovation Ledger (Allowed, but Declared)

Innovation is welcome where it does not break the design system. For each innovation, state **what** it is, **why** it helps users, **which system rule or extension point** it respects, and **how it was checked** not to break consistency or accessibility.

- **Allowed zone**: brand accent within the system's token slots, illustration and imagery, microcopy and tone, empty and onboarding states, motion within the system's motion tokens, and new compositions of existing components.
- **Forbidden zone**: a custom navigation paradigm, redefining a component's meaning (e.g., a link styled and behaving as a primary button), bypassing tokens with hard-coded values, overriding focus/contrast behavior, or mixing components from two systems on one screen.

## 8. Anti-Pattern Checklist

Before presenting the design, verify every item:

- [ ] **No uncited main structure**: grid, navigation, type scale, and component semantics all trace to §7.1.
- [ ] **No memory-only citations**: every source was searched as of the current system date, or is clearly labeled unverified.
- [ ] **No weak sources**: every citation comes from §2.2's allowed tiers and records publisher, URL, published/updated date, and accessed date.
- [ ] **No stale base**: the primary system's maintenance status was checked, and its newest stable generation is used (or the reason for staying on an older one is stated).
- [ ] **No unsourced trends**: every trend in the main structure is backed by a design system adoption or a standards source with confirmed browser support.
- [ ] **No orphan colors**: every color has lineage in §5.
- [ ] **No hard-coded values**: component code uses only semantic or component tokens via `var(--…)`, and the automated check in §6.2 runs in CI.
- [ ] **No parallel token systems**: utility frameworks and themes read the same single token source.
- [ ] **No brand impersonation**: no proprietary logos, typefaces, or full signature brand identity copied.
- [ ] **No Frankenstein UI**: components from different systems are not mixed on one screen.
- [ ] **No silent innovation**: every deviation is in the innovation ledger.

## 9. Fine-Grained Examination & Teaching

After presenting the recommendation, examine the human **dimension by dimension**. Use the language the human understands, keep standard terms visible in parentheses (e.g., 語意色彩 token (semantic color token)), and never accept "OK" or "looks good" as proof.

### 9.1 Present First

1. The recommended primary base system, the rejected alternatives, and why.
2. The matched open-source project (if any) and what it contributes.
3. The citation matrix (§4.3), color lineage (§5), token architecture and enforcement plan (§6), main structure citations (§7.1), and innovation ledger (§7.2).

### 9.2 Examine Each Dimension

Every dimension must pass separately. Ask at least one **explain** question and one **apply** question per dimension:

| Dimension | Explain (Why) | Apply (What Would You Do) |
| --- | --- | --- |
| **Base system & sources** | Why does this base system and generation fit our product better than the rejected one? What is its current maintenance status, and what risk follows? | Open one cited source, check its date against today, and tell me what rule we adopted from it. Here is a source from an aggregator site: can we cite it? Why or why not? |
| **Trends** | Which current trends did we adopt, and what source proves each is stable and supported? | A teammate wants to add a trend they saw on social media. What do you check before it can enter the main structure? |
| **Color** | Where does each core color come from, and why separate raw palette values from semantic tokens? | We need a new "archived" status color. Which token slot and source do you use, and how do you check contrast? |
| **Design tokens** | Why must components consume semantic tokens instead of primitives or raw values, and how does a theme switch work without touching component code? | This PR contains `color: #333; padding: 12px;`. What fails in CI, and how do you fix it? We need a spacing value that is not in the scale: what is the process? |
| **Structure** | Why this grid, spacing base, and navigation model for our content density? | A new settings page is added. Where does it live in the navigation, and which layout pattern applies? |
| **Typography** | Why this type scale and typeface, and what does its license allow? | A heading wraps badly on mobile. Which system rule decides the fix? |
| **Patterns** | Why this pattern for forms/feedback/empty states instead of a custom one? | Show this screen with a violation (e.g., hard-coded color, mixed components, link acting as button) and ask the human to spot and fix it. |
| **Innovation** | Which innovations did we add, and which system rule does each respect? | Propose a new idea. Is it in the allowed or forbidden zone, and why? |

Prefer **visual questions** whenever possible: side-by-side screenshots of a compliant versus a violating screen, a grid overlay, or a theme switch, and ask the human to identify which one breaks the system and why.

### 9.3 Scale to the Change

- **Small change** (one component restyle, one new color): examine only the affected dimensions, the citation for that change, and the Design tokens dimension (every change touches tokens).
- **New page or feature**: examine Design tokens, Structure, Patterns, and any new Color or Innovation entries.
- **New product, redesign, or base-system switch**: examine every dimension.

### 9.4 Evaluate Honestly

- **Pass**: the human explains the reasoning in their own words and answers the apply question correctly for that dimension.
- **Gap**: stop for that dimension. Do **not** proceed out of politeness.
  1. Assess the human's familiarity (beginner / intermediate / experienced in adjacent areas).
  2. Teach the missing concept in their language, using the cited source as the teaching material.
  3. When a visual helps (token mapping diagram, grid overlay, compliant vs. violating screens), follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create a lightweight explainer in `<project-root>/explanation-to-human/`.
  4. Re-examine with a **fresh** question on the same dimension.
  5. Repeat until understanding is verified; only then move to the next dimension.

## 10. Recording Decisions

Once every dimension passes, confirm the approved scope, then record in the project's documentation (e.g., `docs/design-decisions.md` or an ADR):

- Primary and secondary design systems, with generations/versions and the date their status was verified (the system date at research time).
- The token source location, tier structure, naming source, and enforcement configuration (§6).
- The citation matrix, color lineage table, main structure citations, and innovation ledger.
- Matched open-source projects with permalinks and license notes.
- **Revisit triggers**: a major release, deprecation, or maintenance-mode change in the base system; a rebrand; or a new platform target.

This keeps future contributors, human and AI, aligned with the same cited foundation instead of drifting into uncited invention.
