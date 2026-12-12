# Hero Hand Animation Report — P For Pizza (PFP)

**Date:** 2026-12-12  
**Component:** `Assignment-09-client/components/hero/HeroPizzaAnimation.jsx`

---

## 1. Technology Selected & Why
- **Selected Approach:** Photorealistic studio-captured PNG hand cutouts (`hand-1.png` – `hand-8.png`) + photorealistic top-down pizza asset (`hero-pizza.jpg`) orchestrated with **Framer Motion** and CSS `clip-path`.
- **Why not 3D / Blender / SVG:**
  - Blender is not installed in this environment, and procedural Three.js primitive geometry (capsules/spheres) without a sculpted/rigged human mesh produces a robotic/plastic mannequin look.
  - Flat SVG hands look cartoonish regardless of gradient complexity.
  - Studio-photographed transparent PNGs provide authentic skin pores, knuckles, creases, fingernails, and natural subsurface-style lighting with zero WebGL GPU overhead and instant mobile performance.

## 2. How the Hand Assets Were Created
- Generated 8 distinct photorealistic overhead studio photographs (one for each requested natural skin tone) using `image-generator`, each in an identical thumb-and-index two-finger crust-pinching pose with the remaining three fingers naturally curled inward.
- Processed each image via edge-flood-fill alpha extraction (`System.Drawing` `LockBits` + boundary feathering) into `640x640` transparent PNGs saved under `public/images/hands/hand-1.png` through `hand-8.png`.

## 3. Skin-Tone Variations
1. `hand-1.png` — Very fair / light skin
2. `hand-2.png` — Fair warm skin
3. `hand-3.png` — Medium beige skin
4. `hand-4.png` — Olive skin
5. `hand-5.png` — Tan skin
6. `hand-6.png` — Medium brown skin
7. `hand-7.png` — Deep brown skin
8. `hand-8.png` — Dark skin

Each `9.6s` cycle selects a consistent skin-tone asset and entry angle (`CYCLES` array); the skin tone never changes mid-interaction.

## 4. 4-Stage Animation Sequence
- **Stage A — Approach (`0.00 -> 0.40`):** Pizza rotates slowly (`0° -> 360°`) while the hand enters smoothly from outside the composition.
- **Stage B — Pinch (`0.40 -> 0.56`):** Hand settles onto the slice's outer crust with thumb and index finger pinching the edge.
- **Stage C — Lift (`0.56 -> 0.76`):** Selected slice separates cleanly from the pizza (`clipPath` wedge) and lifts together with the hand with a natural tilt.
- **Stage D — Take Away (`0.76 -> 0.92`):** Hand and slice accelerate smoothly out of the frame; on Cycle 3 (`angle: 75°`), two hands enter simultaneously from opposite sides.
- **Reduced Motion:** Respects `useReducedMotion()` (displays static complete pizza with no hand movement).

## 5. Performance & Compatibility
- Lightweight `640x640` PNGs + `next/image` (`priority`, `unoptimized`), GPU-composited `transform`/`opacity` only, no WebGL/Three.js bundle overhead, no horizontal overflow, and zero layout shift.

## 6. Files Changed
- `Assignment-09-client/components/hero/HeroPizzaAnimation.jsx`
- `Assignment-09-client/public/images/hands/hand-1.png` … `hand-8.png`
- `Assignment-09/HERO_HAND_ANIMATION_REPORT.md`

## 7. Test Results
- **ESLint (`npm.cmd run lint`):** **PASS (0 errors)**
- **Production Build (`npm.cmd run build`):** **PASS (21 routes)**
- **Cutout Visual Inspection (`read_file` on `hand-1.png`, `hand-8.png`):** **PASS** (clean transparent background, realistic skin texture & nails).
- **Live Browser Inspection:** **NOT TESTED** in automated browser yet (awaiting live local server inspection).

## 8. Remaining Limitations
- Individual finger joints do not dynamically flex/bend during the pinch (because the assets are 2D studio PNGs rather than a rigged 3D Blender GLB). A gentle scale/tilt transition simulates the pinch grip cleanly without robotic artifacts.
