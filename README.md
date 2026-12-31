# 3ds-Max-V-Ray-Interior-Workflow
A practical reference repository for interior architectural visualization in **Autodesk 3ds Max** and **V-Ray**

## Contents
- `docs/lighting-and-vfb-checklist.md` — Lighting, GI, render settings, and VFB workflow.
- `docs/camera-presets.md` — Focal lengths, vertical tilt, exposure, and clipping plane notes.
- `presets/interior-checklist.json` — Structured checklist data for tracking renders.

# V-Ray Interior Lighting, Render & VFB Checklist

## Lighting Setup
- Lock System & Display Units before adding lights.
- Place V-Ray Sun + Sky (low angle; Size Multiplier `2–4` for softer edges).
- Add window portal / fill lights and interior practicals (`2700K–3500K` warm vs. `6000K–6500K` daylight).
- Add `VRayLightMix` grouped by light role.

## Render Settings
- Bucket mode; Noise Threshold `0.03–0.05` for drafts, `0.01–0.015` for finals.
- GI: Brute Force (primary) + Light Cache (secondary, `1200–2000` subdivs, Retrace `2.0–4.0`).
- Enable `VRayDenoiser` (or OIDN) and render elements (`VRayCryptomatte`, `VRayReflection`, `VRayZDepth`, `VRayRawLighting`).

## VFB Post-Processing
- Balance Exposure and Highlight Burn (`0.1–0.3`).
- Adjust White Balance and subtle contrast.
- Refine ratios live with `LightMix`, add light Bloom/Glare, and save in 16-bit/32-bit (`EXR`/`TIFF`).

# V-Ray Physical Camera Notes (Tight Interiors)

- **Focal Length:** `24mm–28mm` sweet spot (`18mm–22mm` only when space forces it).
- **Height & Tilt:** Eye level (`110cm–140cm`); enable **Auto Vertical Tilt**; prefer **Vertical Shift** over pitching.
- **Exposure:** `f/4.0–f/5.6`, shutter `1/30s–1/60s`, ISO `100–400` (or target EV `6.0–8.5`).
- **Clipping Planes:** Enable **Clipping** and set Near Clipping just past the back wall while keeping **Cast Shadows** enabled on walls.

# V-Ray Interior Checklist (3ds Max)

## 1. Lighting Setup
- **Lock System & Display Units:** Match units (`inches`/`cm`/`mm`) before adding lights for accurate decay.
- **Place V-Ray Sun + Sky:** Low sun angle; Size Multiplier `2–4` for softer window edges.
- **Add Window Portal / Fill Lights:** Place `VRayPlane` lights at openings; keep invisible to camera/reflections if needed.
- **Layer Interior Practicals:** Mix warm (`2700K–3500K`) practicals against cool daylight (`6000K–6500K`).
- **Add `VRayLightMix` Element:** Group lights by role (Sun, Sky, Cove, Spots, Lamps).

## 2. Render Settings
- **Set Bucket Mode & Noise Threshold:** `0.03–0.05` drafts; `0.01–0.015` finals (Max subdivs `24`).
- **Configure GI Engine:** Primary: Brute Force. Secondary: Light Cache (`1200–2000` subdivs, Retrace `2.0–4.0`).
- **Enable `VRayDenoiser`:** Mild/Default or Intel Open Image Denoise (OIDN).
- **Add Key Render Elements:** `VRayCryptomatte`, `VRayReflection`, `VRayZDepth`, `VRayRawLighting`.

## 3. VFB Post-Processing
- **Dial In Exposure & Highlight Burn:** Lower Highlight Burn (`0.1–0.3`) to recover window highlights.
- **Balance White Balance & Contrast:** Neutralize color cast; apply subtle contrast/Filmic tonemapping.
- **Refine with LightMix:** Tune ratios live, then push **To Scene** if keeping changes.
- **Apply Subtle Lens Effects:** Light Bloom/Glare on spots and edges.
- **Save in 16-bit/32-bit Format:** Export `EXR` or 16-bit `TIFF`/`PNG`.
