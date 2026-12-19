# Accessibility Guide (Art & Media)

> Shared guide for **every** visual design, illustration, and media artifact. Read it before finalizing colors, text over imagery, animation, images, audio, or video. Do **not** ship assets until the human understands how each audience—blind, low-vision, colorblind, deaf, motion-sensitive, photosensitive, or on a slow connection—still receives the full meaning, and passes the verification examination.

## 1. Mandatory Up-Front Grounding

1. **Identify the target standard and verify it as of the current system date** (e.g., the current WCAG version and conformance level, plus any legal or contractual requirement in the target market). Present the source (title, organization, URL) to the human.
2. **Treat accessibility as an objective gate**, not a stylistic preference. Contrast ratios, captions, alt text, and flash limits are pass/fail.
3. **Plan verification up front**: decide which checks are automated and which require manual review.

## 2. Required Coverage Checklist

Walk through every area that applies and make the human consciously aware of each decision—and **why** or **why not**:

### Color & Contrast
- **WCAG Contrast**: Verify foreground/background contrast ratios against target WCAG thresholds (AA/AAA) for normal text, large text, and UI components/graphical boundaries—including hover, focus, disabled, and placeholder states, in **both** light and dark themes.
- **Text Over Imagery**: Check contrast at the worst point of the underlying image or video frame, not the average; use overlays, scrims, or solid plates when needed.
- **Colorblindness & Non-Color Cues**: Never encode critical meaning (status, errors, chart series, validation) by color alone. Pair color with icons, labels, patterns, weight, or shape; check palettes under common color-vision deficiencies (deuteranopia, protanopia, tritanopia).

### Text Alternatives
- **Images / Illustrations**: Meaningful, concise `alt` text conveying purpose and content (or empty `alt=""` for purely decorative visuals); long descriptions for complex diagrams or narrative art.
- **Text Baked Into Images**: Avoid it where live text is possible; when unavoidable, repeat the text in alt text or adjacent content.

### Time-Based Media
- **Captions**: Synchronized closed captions, including relevant non-speech cues.
- **Transcripts**: Full verbatim transcripts for audio-only content and for searchability.
- **Audio Description**: Provide it when critical visual action lacks narration.
- **No Unexpected Autoplay Audio**: Audio must not start automatically without a way to pause, stop, or mute it.

### Motion & Photosensitivity
- **Reduced Motion**: Respect `prefers-reduced-motion` for animations, GIFs, parallax, and interactive media (provide static frames, crossfades, or explicit play/pause controls).
- **Flashing**: Avoid rapid flashing/strobing; content must not flash more than three times in any one-second period above the general and red flash thresholds.

### Delivery & Constrained Conditions
- **Slow Connections**: Ensure the core meaning survives when heavy media fails to load (poster frames, fallback images, alt text, lightweight formats).
- **Zoom & Small Viewports**: Confirm text and key subjects remain legible and unclipped at 200% zoom and on small screens.

## 3. Examination Questions (Accessibility)

Ask these as part of the art artifact's examination. Test real comprehension—not yes/no confirmation:

- Which elements would fail first for a low-vision or colorblind user, in dark mode, or on a small mobile screen—and how do you know?
- How will a user who is blind, deaf, motion-sensitive, or on a slow connection still receive the full meaning of this asset?
- Which accessibility checks are automated, which are manual, and what does each one *not* catch?

Prefer visual examination where possible: show two contrast variants or a color-vision simulation and ask the human which one fails and why. If the human cannot answer, follow the teaching loop in [`../../../SKILL.md`](../../../SKILL.md)—assess their level, teach the gap (using [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) when a visual explainer helps), and re-examine with a fresh question—before proceeding.
