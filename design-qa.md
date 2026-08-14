# Design QA — Charlie Puth concert ticket

## Targets and evidence

- Layout reference: `/var/folders/_4/1jkmwx992wx8cdr61hkf7c040000gn/T/codex-clipboard-45d55867-12f5-4d66-9444-b703606c935d.png` (1530 × 1882 px user screenshot) and the existing verified ticket layout.
- Portrait reference: `/var/folders/_4/1jkmwx992wx8cdr61hkf7c040000gn/T/codex-clipboard-8e41157d-6a2b-4a46-9b95-3610848138ce.png`.
- Implementation captures: `charlie-mobile-attached.png`, `charlie-mobile-mid-tear.png`, `charlie-mobile-detached.png`, and `charlie-mobile-portrait-detached.png` (390 × 844 px, deviceScaleFactor 1).
- Intended change: preserve the ticket machine, orange material, responsive structure, controls, and tear behavior while replacing the event identity and copy with a Charlie Puth concert concept and adding a transparent artist cutout.

## Findings

No actionable P0/P1/P2 issues remain.

- Typography: Charlie Puth fits as a two-line 36 px Martian Mono display name without overlap or truncation. Supporting copy retains the source hierarchy.
- Spacing and layout: mobile ticket machine, ticket, success callout, and 44 px controls retain the existing verified geometry. No clipping or overflow at 390 × 844.
- Colors and tokens: the original warm-orange ticket material, dark brown background, muted ink, disabled states, and shadows remain unchanged as requested.
- Image and material fidelity: the supplied portrait was cut out to transparent PNG at `assets/portraits/charlie-puth-cutout.png`. The person, red cable, and microphone remain visible; the sky background is removed. The cutout sits center-right without covering the artist name, event line, or ADMIT ONE strip.
- Copy: YC and Startup School references are removed. Visible identity is now ONE NIGHT ONLY, LIVE IN CONCERT, CHARLIE PUTH, and concept date 08.08.2026. The date is intentionally not presented as a verified real performance.
- Interactions: attached, mid-tear, detached success, ROLL ANOTHER, and SAVE-enabled states were tested after portrait integration. The portrait follows the WebGL tear deformation, and SAVE inlines it before SVG export. The browser console had no warnings or errors.
- Accessibility: semantic controls, hidden page heading, image label, focus styles, 44 px tap targets, and reduced-motion behavior remain available.

## Comparison history

- Initial content pass: retained hidden prior-name logic from the earlier customization.
- Fix: restored the two-line name renderer, changed server-rendered and hydrated content together, replaced all visible YC event copy, and verified the original animation still runs.
- Portrait integration evidence: `charlie-mobile-portrait-detached.png`; final mobile detached state passed with no text collision or overflow.
- Natural-blend refinement: the portrait now uses multiply-style ink absorption, reduced saturation, warm paper tint, and phase-based opacity. It is also painted into both Three.js ticket textures after image decode, so the artist appears on the cylinder and moving ticket during the roll/tear sequence instead of popping in only after detachment.
- Motion evidence: `charlie-natural-blend-mid-tear.png` and `charlie-natural-blend-final.png`. The mid-tear frame confirms the portrait is mapped onto the curved roll and flat moving sheet; the final frame remains aligned with the DOM/SVG ticket. No layout animation or continuously animated blur/filter was added.

## Follow-up polish

- P3: replace the concept date and generic LIVE IN CONCERT line when a real city, venue, date, or tour title is supplied.

final result: passed

## 3D intensity and negative-position refinement — 2026-08-13

- 3D motion: increased pointer tilt from 16° to 24°, horizontal translation from 16 px to 28 px, vertical translation from 16 px to 24 px, reduced perspective distance from 1200 px to 820 px, and added 18 px Z lift.
- Completion control: changed `ROLL ANOTHER` to `再来一次` and retained centered single-button layout.
- Negative portrait: shifted both interlaced and solid layers right by 12 SVG units, from `x=228` to `x=240`; scale, bottom alignment, and lenticular behavior remain unchanged.
- Evidence: `charlie-negative-shifted-right.png`; stronger perspective, right-shifted portrait, and Chinese button are visible.
- Runtime: no browser warnings or errors.

final result: passed

## Negative portrait scale balance — 2026-08-13

- Earlier issue: the red-sweater portrait filled more of its source canvas and appeared noticeably larger than the positive portrait (P2).
- Fix: reduced both negative layers from `220 × 305` at `(210, 8)` to `184 × 255` at `(228, 28)`, preserving their shared center alignment.
- Evidence: `charlie-lenticular-balanced-size.png`; head height and body footprint now visually match the positive portrait more closely.
- Runtime: no browser warnings or errors.

final result: passed

## 3D unrolled-copy correction — 2026-08-13

- Earlier issue: the WebGL ticket texture still called the generic name-splitting helper and rendered `CHARLIE PUTH` during the roll/unroll sequence (P1).
- Fix: the moving-sheet CanvasTexture now uses the fixed title lines `WHATEVER'S` and `CLEVER`, matching the detached SVG and the repeating cylinder texture.
- Evidence: `whatever-clever-roll-mid.png`; attached roll, partially unrolled sheet, and final detached ticket now use consistent copy.
- Runtime: no browser warnings or errors during the checked transition.

final result: passed

## Browser annotation copy update — 2026-08-13

- Comment 1: replaced the left main title `CHARLIE PUTH` with two-line `WHATEVER'S CLEVER` in hydrated SVG, server-rendered HTML, and the 3D roll texture.
- Comment 2: replaced the visible right-stub vertical label with `CHARLIE PUTH`, reduced its size to fit the stub, and removed the duplicate year layer.
- Evidence: `whatever-clever-ticket-final.png`; both annotations are visible without clipping or overlap.
- Runtime: final detached state rendered without browser warnings or errors.

final result: passed

## Multi-stage lenticular reconstruction — 2026-08-13

- Earlier issue: a single static stripe mask read as a striped overlay rather than a physical lenticular image (P1).
- Fix: implemented three angle-dependent optical stages inside the existing pointer-tilt loop:
  1. positive portrait with a subtle vertical lens surface;
  2. mid-angle 2 px / 2 px interlaced portraits with horizontally shifting stripe phase and moving soft-light glare;
  3. extreme-angle 90% solid negative portrait with 10% positive ghosting and residual fine lens lines.
- Evidence: `charlie-lenticular-realistic-mid.png` shows the interlaced transition; `charlie-lenticular-realistic-final.png` shows the clear red-sweater image at maximum tilt.
- Performance: only transform and opacity are updated continuously. No layout reads were added to the animation loop, no blur is animated, and the existing requestAnimationFrame cleanup remains intact.
- Runtime: browser console contains no warnings or errors in the final tilted state.

final result: passed

## Negative portrait legibility correction — 2026-08-13

- Earlier issue: the 62.5% negative / 37.5% positive stripe split fragmented the alternate face and made it difficult to read at mobile size (P1).
- Fix: changed the maximum-tilt stripe duty cycle to 87.5% negative / 12.5% positive, reduced color filtering, and increased portrait brightness while preserving the 8 px lenticular period.
- Final evidence: `charlie-red-lenticular-clear.png`. Face, hand, red sweater, and pose are now immediately legible; only a thin optical stripe remains.
- Runtime: final detached and tilted state rendered without browser warnings or errors.

final result: passed

## Red-sweater portrait negative — 2026-08-13

- New source: `/var/folders/_4/1jkmwx992wx8cdr61hkf7c040000gn/T/codex-clipboard-edb49b9b-55cb-4db6-92f4-4d1a997763aa.png`.
- Asset: `assets/portraits/charlie-red-negative-cutout.png`, transparent PNG retaining hair, face, hand, red sweater, shirt collar, shoulders, arms, and torso.
- Placement: the negative portrait now uses the exact positive portrait image box: `x=210`, `y=8`, `width=220`, `height=305`, `xMidYMid meet`.
- Interaction evidence: `charlie-red-lenticular-final.png`. The alternate portrait is restricted to the right-side portrait region; artist name, event line, and ADMIT ONE stub remain readable.
- Runtime: no browser warnings or errors.

final result: passed

## Transparent negative-image correction — 2026-08-13

- Earlier issue: the pale photographic background remained inside the striped negative layer, reducing object contrast and making the alternate image hard to recognize (P1).
- Fix: generated a background-extraction edit, removed its flat chroma key locally, and replaced the source with `assets/portraits/walkman-negative-cutout.png`. The complete cassette player, headphones, metal headband, and cable are retained with transparent surroundings.
- Visibility fix: switched the negative layer from multiply to normal compositing, increased its stripe duty cycle from 50% to 62.5%, and restored near-original object brightness and contrast.
- Final evidence: `charlie-ticket-cutout-negative-final.png`, captured in the active left-tilt state at the current mobile-sized browser layout.
- Runtime: the corrected state rendered with no browser warnings or errors.
- Result: the Walkman and red headphone cup are immediately recognizable while Charlie remains visible through alternating bands; ticket copy and controls remain functional.

final result: passed

## Lenticular interaction QA — 2026-08-13

- Source visual truth: browser capture `reference-lenticular-left.png` from `https://6a7a82d8c552d09b842c73e2--magical-moxie-dee433.netlify.app/`, left-drag image-change state.
- User-supplied negative image: `/var/folders/_4/1jkmwx992wx8cdr61hkf7c040000gn/T/codex-clipboard-0698656a-5c02-40ec-9641-43ebbbd8b156.png` (1470 × 864 px).
- Implementation evidence: `charlie-ticket-lenticular-final-v2.png`; combined comparison: `lenticular-side-by-side.png`.
- Comparison geometry: source and implementation browser captures are 1280 × 720 px at DPR 2; compared in the same left-tilt interaction state. No density normalization was required.
- Full-view comparison: both states use perspective rotation plus dense vertical image-interlace lines. The implementation intentionally keeps the existing orange ticket, typography, cutouts, controls, and stage rather than copying the reference card frame.
- Focused-region comparison: the ticket/card image region was inspected at full capture resolution. The supplied Walkman and headphones remain recognizable under the stripe mask, while Charlie remains visible in alternating bands.

### Findings

No actionable P0/P1/P2 issues remain.

- Fonts and typography: existing Martian Mono concert hierarchy remains unchanged and readable above the image layers.
- Spacing and layout rhythm: the negative image is clipped to the 395/520 main ticket area and does not cover the ADMIT ONE stub or alter ticket geometry.
- Colors and tokens: the source's optical-card behavior is adapted to the existing warm orange/brown palette through sepia, multiply, reduced brightness, and ticket grain.
- Image quality and fidelity: the supplied 1470 × 864 image is stored locally at `assets/portraits/walkman-negative.png`; no hotlink or placeholder is used.
- Copy and content: Charlie Puth concert copy is preserved.
- Interaction: horizontal pointer movement adjusts 3D perspective, stripe phase, and negative-image reveal. Touch pointers are also accepted; moving back toward center restores the Charlie image. Tear/settle phases suppress the negative layer to avoid animation flicker. Reduced-motion mode leaves the negative layer off.
- Runtime: the final local state rendered with no browser warnings or errors.

### Comparison history

- Initial pass: the negative image occupied only the portrait slot, so the Walkman was not legible enough (P2).
- Fix: expanded the negative image across the ticket's main panel while retaining the right stub and overlaid ticket copy.
- Second pass: stripes were visually wider and brighter than the source (P2).
- Fix: reduced the stripe period from 14 px to 8 px and darkened/warmed the negative layer. Post-fix evidence is `charlie-ticket-lenticular-final-v2.png`.

### Follow-up polish

- P3: add optional gyroscope permission UI if hands-free physical device tilt is wanted; current mobile interaction uses direct horizontal touch movement.

final result: passed
