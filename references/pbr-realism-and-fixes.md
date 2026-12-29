# PBR Realism, Architecture & Z-Up Fixes (v1.8.0)

Production lessons verified while building *Di Desa Melati — Mbah Karto* (9:16, 62.6s). Apply these defaults whenever generating new `sams-animation-roblox` films so every render starts polished and bug-free.

## 1. Procedural PBR Textures & Bump/Normal Maps
Always generate Canvas2D diffuse textures paired with tangent-space bump/normal maps (`buildBumpMap`) rather than flat `MeshStandardMaterial` colors:
- **Roof tiles (`texRoofTiles`)**: staggered curved terracotta clay tiles, overlap shadows, subtle moss/weathering variation (`normalScale: 1.25`). Keep 3–4 roof variants (warm terracotta, weathered clay, slate, dark brown).
- **Ground & soil (`texDrySoil`, `texGrass`, `texPavingRoad`, `texStone`)**: cracked dry earth vs lush grass blades vs staggered paving blocks with mortar joints.
- **Walls & timber (`texWallStucco`, `texBrick`, `texWood`)**: trowel stucco smears + brick wainscoting plinth along lower house walls; wood plank grain for doors, carts, fences, signs.
- **Trees (`texBark`, `texFoliage`)**: deep furrowed vertical bark fissures + subtle lower moss (`normalScale: 1.5`) on tapered cylindrical trunks with 4 root buttresses and forked limbs; dense overlapping leaf clusters on rounded multi-puff canopies (never bare low-poly icosahedrons).
- **Clothing & hair (`texShirtRealistic`, `texLegRealistic`, `texHairStrands`)**: cross-weave fabric grain, drape folds, stitched hems (supports Indonesian *lurik*, *batik*, aprons, patches); diagonal denim/twill weave with stitched side seams, ankle creases, and laced sneakers; directional combed hair strands with specular sheen band.

## 2. Sculpted Rounded Avatars & HD Expressive Faces
- Use `RoundedBoxGeometry` with higher segments (`seg: 4–5`) and soft bevels (`0.042–0.092`) instead of sharp blocks: rounded hip/chest torso, neat collar torus ring, spherical shoulder caps, rounded hands, smooth cylindrical neck, plump vinyl-toy head, and rounded sneaker toe caps with white soles.
- Build the 4×2 sticker face sheet at **256×288 per cell (1024×576 atlas)** with glossy oval eyes, **dual white specular catchlights**, soft radial cheek blush, expressive curved brows/mouths, optional styled mustaches (`mustacheCol`), round glasses, and gentle wrinkle lines.

## 3. Varied House Models & Exact Z-Up Gable Roof Fix
Mix architectural silhouettes on the same street instead of cloning one box house:
- `joglo`: stepped trapezoidal upper crown + wide lower skirt + open wooden *pendopo* terrace.
- `limasan`: wide hipped roof + ridge beam + timber corner pilasters.
- `warung`: long sloped front awning + wooden serving counter + hanging signboard.
- `tingkat`: two-story house with upper wooden balcony balustrade + shuttered upper windows.
- `kampung`: simple gable (*pelana*) cottage.

**Critical Z-up extrusion rotation (`SET.rotation.x = -PI/2`)**:
```js
const gGeo = new THREE.ExtrudeGeometry(gShape, { depth: rw, bevelEnabled: false });
gGeo.translate(0, 0, -rw / 2);
gGeo.rotateY(PI / 2);
gGeo.rotateX(PI / 2); // CORRECT: Z-up peak! Never use rotateZ(PI/2), which flips the roof sideways.
gGeo.computeVertexNormals();
```

## 4. Signboards, Street Lamps & Camera Clearance
- **Signboards**: always mount on a **solid wooden backing frame** with rear brackets and use `ctx.fillText(text, x, y, maxWidth)` so text never clips borders. Place the board bottom **strictly above** any sloped awning/porch eave (`szOff >= base + 2.78` for *warung/joglo*).
- **Street lamps**: place poles strictly *between* house lots so zero posts block house signs or doors.
- **Southern row & camera corridor**: push the opposite-side row of houses well back (e.g. `y <= -10.8`) and keep street cameras inside the clear road corridor so foreground roofs never block the lens.

## 5. Character Direction & Anti-Collision Checklist
- Never leave default background villagers all facing `-Y` straight at the camera; assign varied conversational/directional yaw angles (along the street, toward shops, or facing each other in pairs).
- In every shot (`setFrame`), explicitly position **every** nearby named actor — never rely on a character's default idle spot if another actor walks near it (prevents silent clipping/stacking like AKU intersecting MBAH KARTO in close-ups).
- Keep arms holding props (hoe, basket, lantern) slightly angled outward (`arm.rotation.z ±0.25..0.38`) so props never pass through the torso.

## 6. Realistic Props in Z-Up & Soft Steam
- **Spoked rubber wheels** (`TorusGeometry.rotateX(PI/2)` + metallic rim + hub + radial spokes): stand upright in the XZ plane with axle along Y. Roll them forward along X with **`wheel.rotation.y`**, **never** `rotation.z` (which spins the wheel horizontally!).
- **Indonesian *gerobak bakso***: wood frame cabinet, painted front panel, stainless countertop, glass *etalase* containing white bowls & meatballs, round stainless *dandang* pot with broth & ajar lid, push handles, front legs, upright spoked wheels.
- **Steam/smoke**: use layered translucent radial-gradient soft mist planes that rise, drift, expand, and fade via `Math.sin(u * PI)` — never opaque low-poly spheres.

## 7. Scenic Backdrop, Reflective Puddles & Soft Shadows
- **Background vista** (behind northern houses looking `+Y`): sculpted descending terraced valley mesh + meandering river with scrolling `texRiverWater` offset & bank boulders + distant volcanic peak (`texVolcanoRock`, radial erosion ridges, drifting summit plume) + soft drifting translucent mist bands (`camera.far >= 420`, sky dome radius `>= 220`).
- **Reflective road puddles**: place organic shapes flush above the road (`z = 0.048`) framed by a dark wet-stone rim (`opacity: 0.46`) and expanding ripple rings. When multiple puddles share the same Z plane, pass an **array of `THREE.Shape`** into **one single `Reflector`** instance (`textureWidth: 320, textureHeight: 320`) so WebGL computes the reflection pass **once per frame** instead of once per puddle!
- **Thin soft contact shadows**: `PCFSoftShadowMap` with `shadow.radius = 4.2`, `bias = -0.0003`, `normalBias = 0.025`.

## 8. Captions & Smooth Sub-Frame Motion
- **Lower, cleaner subtitles**: prefer `y: 1495`, `size: 116` (CSS preview `66u`, `-webkit-text-stroke: 13u`) so captions sit cleanly near the bottom without covering faces, hands, or props.
- **Smooth continuous playback**: compute continuous floating frame `f = clamp(1 + t * FPS, FIRST, LAST)` rather than integer-stepping; pair `easeInOutCubic` for camera/walks, `easeOutBack` for bloom/card pops, continuous breathing on all characters, breeze sway on tree crowns & bushes, and subtle lantern flicker.
- **Original safe BGM**: when users supply unverified YouTube audio, recommend generating an original vocal-free instrumental track (or selecting *No attribution required* from YouTube Audio Library), ducked under narration with sidechain compression, EQ carve around `2.2 kHz`, fade-in/out, mastered to `-14 LUFS`.

## 9. Offline Headless MP4 Render Notes
- When sandboxed Chrome cannot reach CDNs or localhost proxies, vendor `three.module.js`, `RoundedBoxGeometry.js`, and `Reflector.js` into `vendor/` and load via `file://` with `--allow-file-access-from-files`.
- Split long CPU SwiftShader renders across 2 parallel headless Chrome workers piping MJPEG into `ffmpeg`, concat, Lanczos-upscale to `720×1280 @ 30fps`, and mux the mastered `-14 LUFS` stereo WAV with `-movflags +faststart`.

## 10. Realistic Alternating-Leg Walk Cycle
Every walking or running character must alternate legs smoothly with natural upper-body counter-motion (never sliding stiffly across the ground):
```js
function walkPose(av, f, spd = 0.28, amp = 0.45) {
  const ph = f * spd;
  const s = Math.sin(ph) * amp;
  // Alternating left/right legs
  av.legL.rotation.x = s;
  av.legR.rotation.x = -s;
  // Opposite arm counter-swing
  av.armL.rotation.x = -s * 0.72;
  av.armR.rotation.x = s * 0.72;
  // Natural double-frequency vertical stride bounce & hip weight shift
  av.hips.position.z = 2 * S + Math.abs(Math.sin(ph)) * 0.035;
  av.hips.rotation.z = Math.sin(ph) * 0.055;
  // Subtle head stabilization bob
  av.neck.rotation.x = Math.cos(ph * 2) * 0.035;
}
```
- Match `spd` and `amp` to the character's movement speed and role (elderly slow stroll: `spd ~ 0.20, amp ~ 0.32`; casual walk: `spd ~ 0.28, amp ~ 0.45`; kids racing/running: `spd ~ 0.48, amp ~ 0.70`) so feet feel grounded instead of skating.
- Always pair walking segments with `easeInOutCubic` travel curves and return characters to `resetPose(av)` + gentle `applyBreath(av, f, phase)` when idle.
