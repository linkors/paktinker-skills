# Part 1: Camera Angles — Verified Prompting Reference (by @paktinker)

AI image and video models frequently ignore generic angle labels like `"eye level shot"` or `"high angle"`. Instead of relying on labels alone, describe **exact camera height, lens pitch/roll, horizon line position, and visible crop boundaries**.

---

## 1. Quick Angle Selector Table (10 Angles)

Use the 3 reusable keywords for the requested angle, replacing `[placeholders]` with details from the user's scene:

| # | Camera Angle | Effect & Best Use | 3 Core Reusable Keywords | Key Prompting Tip |
|---|---|---|---|---|
| 01 | **Eye Level Shot** | Intimate, honest, equal emotional connection (monologues, confessions, decisions) | `face fills ~80% of the frame height` • `strictly horizontal at exact pupil height (0° pitch, 0° roll)` • `head upright, ears level, looking directly into lens` | Do NOT describe clothing below the upper chest/collar, or the AI will automatically zoom out. |
| 02 | **Shoulder Level Shot** | Natural dialogue with subtle authority and presence (short 1.5–2s dialogue beats) | `bottom edge cuts just below shoulder line` • `camera strictly at shoulder height (lower than eyes)` • `very slight 5-degree upward pitch` | Do NOT describe chest/waist/arms below shoulders; keep 2s dialogue to 3–4 words max. |
| 03 | **Low Angle Shot** | Dominant, powerful, heroic, imposing (reveals, bosses, victories) | `camera very low at knee height (~0.6m)` • `tilted sharply upward at ~30 degrees` • `horizon line sits very low near bottom edge` | Pair with a wide lens (`24mm`) and mention background walls/buildings leaning inward toward the top center. |
| 04 | **High Angle Shot** | Small, vulnerable, isolated, pressured (defeat, loneliness, being watched) | `camera high overhead (~3.5m above ground)` • `angled steeply downward at ~40–45 degrees` • `horizon pushed above top edge — no sky visible` | Explicitly write `"no sky visible"` so the horizon is forced off the top edge of the frame. |
| 05 | **Hip Level Shot** | Shifts focus to hands, belt/waist actions, and quiet authority before action | `camera low at waist/belt height (~0.95m)` • `horizon line sits LOW directly behind [waist/belt]` • `almost NO floor is visible behind subject` | Add a tactile hand gesture near waist height and specify generous ceiling/upper-background space. |
| 06 | **Knee Level Shot** | Intense momentum, footsteps, dynamic entrances | `strictly at knee height (~0.50m off the ground)` • `NOT lying flat on the floor` • `horizon line and vanishing point sit VERY LOW` | Write `"NOT flat on the floor"` so it doesn't collapse into Ground Level; for walking video, name which foot is already forward. |
| 07 | **Ground Level Shot** | Tactile surface texture, puddles/reflections, immersive chases & step transitions | `lens rests literally flat on [asphalt/ground] (~4cm)` • `strictly lower-body framing from [ground] to [knees/thighs]` • `horizon sits literally flat along the [ground] surface` | Crop strictly to lower body/feet (no face/head) so the lens stays physically anchored to the surface. |
| 08 | **Dutch Angle / Tilt** | Tension, unease, paranoia, psychological threat (thrillers, tight corridors) | `camera deliberately rolled sideways by ~22 degrees` • `ZERO vertical or horizontal lines parallel to frame edges` • `background lines slant diagonally at ~22-degree angle` | Always state `"ZERO vertical or horizontal lines parallel"` so the entire world tilts, not just the character's head. |
| 09 | **Bird's Eye View** | Flat geometric patterns, crowd flow, objective God's-eye view | `90-degree vertical Bird's Eye View / Overhead Shot` • `pointing 90 degrees straight down like a map` • `ZERO sky, ZERO horizon, ZERO walls, ZERO slanted perspective` | Explicitly ban sky, horizon, walls, and slanted perspective to achieve a true flat orthographic `90°` shot. |
| 10 | **Aerial Shot** | Epic establishing shots, world-building scale, tiny subject vs vast landscape | `soaring at extreme high altitude (~40m up, pitched down ~30°)` • `small lone figure (~12–15% of frame height)` • `high rear-3/4 aerial angle` | Keep the subject small (`~12–15%` frame height) and use a wide lens (`20mm`) so the landscape dominates. |

---

## 2. Global Camera-Angle Prompting Rules

Apply these whenever generating prompts to keep camera angles accurate:

1. **Crop-Boundary Rule (Anti-Zoom-Out):**
   - Only describe outfit details that are **actually inside the target frame**. Mentioning boots, belts, or pants in a close-up forces image models to pull back.
   - Always state exact **top and bottom crop edges** plus approximate subject frame percentage.
2. **Anti-Stiff Video Motion (Lock the Camera, Not the Body):**
   - Never write `"stands firmly"`, `"composed"`, or `"frozen"` in video prompts — it makes characters move like mannequins.
   - Lock **only the camera** (`camera stays completely locked ... zero pan, zero tilt, zero zoom`) and add natural micro-motion (`shifts weight subtly`, `shoulders gently rise and drop as she breathes`, `relaxed natural blink`, `fluid organic human posture, not stiff or frozen`).
3. **Walking Direction Lock (for Image-to-Video):**
   - When animating a walking keyframe, explicitly state **which foot is already planted forward** and the **exact screen direction of travel** (e.g., *"without stepping backward or reversing, her forward left boot is already planted pointing downward..."*).

---

## 3. Reusable Prompt Assembly Template

When asked to write a camera-angle prompt, assemble it in these 4 clean blocks:

1. **Style & Subject:** `Candid, unretouched [aspect ratio] photograph of [Subject / reference anchor].`
2. **Framing & Angle (use the 3 Core Keywords above):** Exact crop boundaries + camera height + pitch/roll + subject pose/gaze matching that angle.
3. **Visible Subject Details & Lens:** Only visible outfit/subject details inside the crop + matching focal length (`85mm` tight, `50mm` shoulder, `35mm` mid/hip/high/dutch, `28mm` knee, `24mm` low/ground/overhead, `20mm` aerial).
4. **Background Alignment Proof:** Explicitly state **where the horizon line and vertical/diagonal lines sit** relative to the frame borders so the AI cannot cheat the perspective.
