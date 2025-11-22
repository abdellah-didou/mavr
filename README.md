# MAVR - Cube & Sphere A-Frame Demo

This small demo shows an A-Frame scene with a rotating cube that continuously cycles through hues and a stationary sphere beside it. The page includes logic to pause/resume the cube and to compare colors between the cube and the sphere.

Files
- `index.html` — single-file demo containing the A-Frame scene and all scripts.

Quick summary of behavior
- The cube rotates and cycles color by changing hue over time (HSL -> HEX).
- Clicking the cube toggles pause/resume for both rotation and color cycling.
- When pausing, the script compares the cube's paused color to the sphere's color. If they are visually close, the page shows a congratulatory overlay message.

Important code sections (inside `index.html`)
1. Scene markup
   - `<a-box id="cube">` — the cube. Positioned at `0 1.2 -3`.
   - `<a-sphere id="sphere">` — the sphere beside the cube at `1.5 1.2 -3`.
   - `<div id="message">` — fixed overlay used to show messages.

2. Color helper: `hslToHex(h, s, l)`
   - Converts HSL values to an RGB hex string (e.g. `#ff00ff`). The cube uses this to set its color while cycling hue.

3. Animation loop: `loop(ts)`
   - Uses `requestAnimationFrame`.
   - When not paused, increments `currentRotation` and `currentHue` using configured speeds, updates the cube's `rotation` and `color` attributes.

4. Pause toggle
   - Clicking the cube flips `paused`.
   - If the cube is paused, the script compares colors and may display the congratulatory message.

5. Color normalization: `normalizeColorToHex(input)`
   - Uses a temporary canvas 2D context to resolve various CSS color notations (named colors like `green`, hex strings, or `rgb(...)`) into a canonical `#rrggbb` hex string.

6. Nearest-name mapping & visual matching
   - A small palette `SIMPLE_COLORS` maps a handful of common names to hex.
   - `nearestColorName(hex)` finds the nearest palette entry by RGB distance.
   - On pause the script computes RGB distance between cube and sphere colors and shows the message if the distance is below a threshold (default `2000`).

Tuning
- `rotationSpeed` — degrees per second rotation speed.
- `hueSpeed` — degrees per second hue change speed.
- `saturation` and `lightness` — control the HSL color richness and brightness.
- `threshold` — in the pause-matching code, squared RGB distance threshold for showing the message (lower means stricter match).

Notes and possible improvements
- Current color distance uses simple squared Euclidean distance in RGB. For perceptually accurate matches, converting to CIELab and comparing there is better.
- The message overlay is a simple HTML element. If you prefer a 3D text inside the A-Frame scene, replace it with an `a-text` entity.
- The sphere color can be changed manually in `index.html` or dynamically set from the cube's current hue.

How to run
- Open `index.html` in a browser (double-click or serve over a local HTTP server).
- Click the cube to pause/resume and test the color matching behavior.

If you want, I can:
- Replace the RGB-distance matching with Lab-distance matching for better perceptual results.
- Add UI controls (sliders) to adjust `hueSpeed`, `saturation`, `lightness`, and `threshold` live.
- Make the sphere sample a color from the cube on demand (button) or continuously follow the cube.
