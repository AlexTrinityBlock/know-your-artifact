# Illustration & Media Guide

> Read this guide before commissioning, generating, illustrating, recording, editing, or shipping any illustration, generated imagery, audio/video asset, animation, or interactive media. Do **not** generate final deliverables, publish media, or lock in irreversible style choices until the human understands the aesthetic, technical, accessibility, and legal/ethical trade-offs and passes the verification examination.

## 1. Mandatory Up-Front Grounding

Before creating or generating media:

1. **Define the communicative role of the media**:
   - What story, concept, or emotional cue must this asset convey that plain text or simple UI cannot?
   - Is this a one-off hero piece or part of a multi-asset series that must hold together visually and tonally over time?
2. **Compare 2–3 creative or production approaches** (for example: bespoke illustration vs. photography vs. procedural/vector graphic vs. AI-generated concept vs. omitting decorative media altogether). Clarify time, cost, editability, consistency, and rights trade-offs for each.
3. **Verify current legal, platform, and tool policies** before using generative models, stock audio/video libraries, or copyrighted reference material (terms of service, commercial rights, and disclosure requirements evolve frequently).

## 2. Required Coverage Checklist

Systematically walk through every area that applies to the media artifact and make the human consciously aware of each decision—and **why** or **why not**:

### Artistic Direction, Composition & Consistency
- **Artistic Direction & Storytelling Intent**: Subject, mood, narrative beat, metaphor, and point of view. Confirm whether the piece should feel literal or abstract, timeless or timely, warm or austere, and verify it supports—rather than distracts from—surrounding content.
- **Composition & Focal Point**: Rule of thirds, leading lines, figure-ground separation, visual weight, framing, and safe margins for text overlays or UI chrome. Identify the single primary focal point and check that it reads clearly at thumbnail size (the "squint test").
- **Style Consistency Across a Series**: Anchor shared rules across multiple illustrations, frames, or episodes—line weight, texture/grain, lighting direction, color palette, lens/perspective, proportions, and character sheets. Define how future assets will be checked for drift against the anchor reference.

### Legal, Ethical & Disclosure Responsibilities
- **Copyright & Originality**: Verify ownership, license, and commercial-use rights for all source layers, brushes, textures, stock footage, sound effects, music beds, and generated outputs. Account for jurisdictional limits on copyrightability of purely AI-generated works.
- **Style Appropriation & Artist Rights**: Avoid prompting for or replicating a living artist's signature style or distinctive body of work without permission. Ground direction in broader movements, technical media traits, or original reference briefs.
- **Likeness, Privacy & Model Releases**: Do not depict identifiable real people (living or deceased), private voices, or private property in misleading, endorsing, or unauthorized contexts. Confirm written model/voice/property releases where required.
- **Trademark & IP Hygiene**: Check outputs for accidental logos, branded packaging, recognizable copyrighted characters, or protected landmarks that could imply false endorsement or trigger infringement claims.
- **AI-Disclosure Responsibilities**: Determine where and how AI assistance or synthesis must be disclosed (platform rules, client contracts, regulatory obligations, editorial standards, and audience trust). Plan clear provenance metadata or visible labeling where applicable.

### Technical Deliverables & Accessibility
- **Resolution, DPI & Print vs. Screen**: Set native pixel dimensions from the largest intended display size (including 2x/3x high-DPI displays). Distinguish **PPI/DPI for print** (typically 300 DPI at physical output size with bleed/trim/safe margins) from web display pixel dimensions.
- **Color Space (`sRGB` vs. `CMYK` / Wide Gamut)**: Deliver web and standard screen assets in `sRGB` (with embedded color profiles). Convert and soft-proof print deliverables for `CMYK` / spot inks to prevent unexpected saturation loss or muddy shadows. For video, confirm target color space and dynamic range (e.g., Rec.709 vs. HDR).
- **Compression, Codecs & Delivery Weight**: Balance fidelity against load time and streaming reliability—image compression (`WebP`/`AVIF`/`PNG`/`JPEG`), video containers/codecs/bitrates (e.g., H.264/MP4, WebM, HLS/DASH), audio sample rate/loudness/format (e.g., WAV master vs. AAC/Opus/MP3 delivery). Always archive an uncompressed or lossless **master copy** separately from lossy delivery exports.
- **Captions, Transcripts & Alt-Text**:
  - **Images / Illustrations**: Meaningful, concise `alt` text conveying purpose and content (or empty `alt=""` for purely decorative visuals); long descriptions for complex diagrams or narrative art.
  - **Video / Audio**: Synchronized closed captions (including relevant non-speech cues), full verbatim transcripts for audio-only and searchability, and audio descriptions when critical visual action lacks narration.
- **Reduced-Motion & Photosensitivity Accessibility**: Respect `prefers-reduced-motion` for animations, GIFs, parallax, and interactive media (provide static frames, crossfades, or explicit play/pause controls). Avoid rapid flashing/strobing patterns that risk photosensitive seizures. Prevent unexpected auto-playing audio.

### Iteration & Critique Checkpoints
- **Staged Review Gates**: Break production into explicit checkpoints before expensive final polish—(1) creative brief & references, (2) rough thumbnails / storyboard / script / audio scratch, (3) style frame & palette/lighting test, (4) full draft with accessibility assets, and (5) final technical QA across target devices/players.
- **Objective Critique Criteria**: Review against brief alignment, focal clarity, series consistency, edge/artifact inspection (especially hands, text, seams, lip-sync, audio clipping, compression banding), accessibility parity, and legal clearance.

## 3. Strict Questioning, Teaching & Gatekeeping Workflow

Follow this loop strictly **before finalizing deliverables or publishing media**:

1. **Present the structured plan** for the media artifact, clearly highlighting:
   - Artistic direction, storytelling intent, focal composition, and series consistency rules
   - Chosen production method (and rejected alternatives with rationale)
   - Copyright, style-appropriation, likeness, trademark, and AI-disclosure implications
   - Technical deliverable specs (resolution/DPI, color space, compression/masters, captions/alt-text, reduced-motion)
   - Planned iteration and critique checkpoints
2. **Conduct a moderately in-depth examination** in the language the human understands. Test real comprehension—not yes/no confirmation:
   - *Why* does this composition, medium, and style direction communicate the intended story better than the alternative—and how will consistency hold across future assets in the series?
   - What ethical, copyright, likeness, trademark, or AI-disclosure risks apply to this specific asset, and what concrete steps mitigate them?
   - What breaks if you mix up color spaces (`sRGB` vs. `CMYK`), ship below target resolution/DPI, or fail to archive a lossless master before lossy compression?
   - How will a user who is blind, deaf, motion-sensitive, or on a slow connection still receive the full meaning of this media?
   - Which concrete defects must be caught at rough/style-frame checkpoints so they are not baked into final high-cost renders?
3. **Evaluate the human's answers honestly**:
   - **Pass**: The human accurately explains the aesthetic, technical, accessibility, and legal/ethical reasoning and trade-offs in their own words. Proceed only with the approved scope.
   - **Gap / Confusion**: Stop immediately. Do **not** proceed out of politeness.
     1. Assess the human's current familiarity level (beginner / intermediate / experienced in adjacent areas).
     2. Teach the missing concept clearly in their own language, without condescension.
     3. Whenever a visual or multi-page walkthrough will help (e.g., color-space gamut comparisons, focal-point diagrams, compression artifact side-by-sides), follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create lightweight explanations in `<project-root>/explanation-to-human/`.
     4. Re-examine the human on the previously missed concept with a fresh question.
     5. Repeat until understanding is genuinely verified.

## 4. Recording Decisions

Once the human passes the examination, briefly confirm the agreed creative direction, deliverable specifications, accessibility plan, and disclosure/rights clearance before generating final outputs. When appropriate, record the finalized decisions (style anchor notes, master/export spec table, asset provenance and AI-disclosure log, and critique checkpoint status) in the project's documentation or an `explanation-to-human/` summary so future contributors can reproduce the series consistently.
