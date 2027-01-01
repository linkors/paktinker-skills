---
name: camera-skills
description: >-
  Cinematography prompting skill for AI image and video generators covering
  Camera Angles, Camera Movement, and Shot Sizes & Framing. Use whenever the
  user asks to control camera height, pitch, roll, horizon, movement, or framing
  in AI image/video prompts (Muse Image, Nano Banana, Flux, Midjourney,
  HappyWan, Veo, Seedance, Kling, Runway) without the AI zooming out, ignoring
  the angle, or producing stiff motion.
---

# Camera Skills for AI Image & Video (by @paktinker)

AI image and video models frequently ignore generic cinematography labels like `"eye level shot"`, `"high angle"`, or `"cinematic pan"`. This skill gives you verified, concrete camera-positioning keywords, motion rules, and framing structures so prompts land accurately on the first try.

## Progressive Disclosure Routing

Load only the reference file needed for the user's current request:

| Topic | Status | Reference File |
|---|---|---|
| **Camera Angles** (10 angles: Eye, Shoulder, Low, High, Hip, Knee, Ground, Dutch, Bird's Eye, Aerial) | Available | `references/01_camera_angles.md` |
| **Camera Movement** (pans, tilts, dollies, tracking, crane, handheld, zoom, etc.) | Coming soon (Part 2) | `references/02_camera_movement.md` |
| **Shot Sizes & Framing** (ECU, CU, MCU, MS, Cowboy, MFS, FS, WS, EWS, OTS, etc.) | Coming soon (Part 3) | `references/03_shot_framing.md` |

## 3 Universal Camera Prompting Rules

Apply these across all camera prompts:

1. **Crop-Boundary Rule (Anti-Zoom-Out):** Only describe outfit or subject details that are **actually inside the target frame**. Mentioning boots, belts, or pants in a close-up forces image models to pull back. Always state exact **top and bottom crop edges** plus approximate subject frame percentage.
2. **Anti-Stiff Video Motion (Lock the Camera, Not the Body):** Never write `"stands firmly"`, `"composed"`, or `"frozen"` in video prompts — it makes characters move like mannequins. Lock **only the camera** (`camera stays completely locked ... zero pan, zero tilt, zero zoom`) and add natural micro-motion (`shifts weight subtly`, `shoulders gently rise and drop as she breathes`, `relaxed natural blink`, `fluid organic human posture, not stiff or frozen`).
3. **Walking Direction Lock (Image-to-Video):** When animating a walking keyframe, explicitly state **which foot is already planted forward** and the **exact screen direction of travel** so the generator does not step backward to reset direction.

## Credits & Mentoring

Created by **@paktinker**.
Want 1-on-1 private mentoring on AI video workflows & cinematic prompting?
**Private Mentoring:** https://lynk.id/paktinker/d7rjwoxlpdrl
