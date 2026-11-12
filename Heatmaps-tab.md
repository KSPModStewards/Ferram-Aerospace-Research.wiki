## Overview

The Heatmaps tab sweeps a grid of speed and altitude for the craft in the editor and colors every cell by two answers: can it hold level flight there, and are its stability derivatives the right sign there. One Run fills both maps over the same grid, so you can read where the aircraft can fly against where it flies well.
<img width="915" height="1154" alt="Screenshot 2026-11-11 201753" src="https://github.com/user-attachments/assets/5ecaf4f7-ad33-4d86-9fac-44e62c45f057" />

- **Performance envelope map** (one per engine type, plus a combined map): for each cell, trims the aircraft for level flight, compares drag against available thrust, and reports throttle, fuel flow, endurance, range, climb rate, AoA and L/D.
- **Stability map** (one, shared): counts how many of 11 stability derivatives have the wrong sign at each cell.

Use it to find the ceiling, top speed and best cruise point of a design, to see where a change helped or hurt, and to spot speed/altitude bands where the aircraft goes unstable. Results are cached per craft and carried into the flight scene, where the tab shows your live position on the same map.

## Opening the tab

In the VAB or SPH, open the FAR editor window and pick **Heatmaps** from the mode row (Static, Data + Stability, Simulation, Heatmaps, Reentry, Engine Deck). On this tab the window grows to fill most of the screen height so the maps get room.

1. Build or load the craft and let FAR finish voxelizing. **Run Sweep** stays greyed out while a voxel rebuild is queued.
2. Pick the body in the selector at top right if the default isn't what you want to simulate. Changing body resets the altitude range to a suggested ceiling for that atmosphere, since scale height differs (Kerbin about 5.6 km, Earth about 8.5 km).
3. If this craft has been swept before (same name and part count), its newest cached map loads on its own. Otherwise set the ranges and press **Run Sweep**.

## Reading the heatmap

<img width="664" height="407" alt="Screenshot 2026-11-11 232233" src="https://github.com/user-attachments/assets/b6e96409-073e-4802-8fc3-e04d02c13f70" />

Every map shares the same axes: speed across (Mach, or true airspeed in m/s), altitude up (km). Each cell is one steady level-flight condition at the mass picked on the Fuel slider. Hover over any cell for its numbers; the color is only a quick read.

### Envelope map colors

Flyable cells sit on a ramp from **red (worst) through orange, yellow, green and blue to indigo (best)** for the selected Color-by metric. The ramp spans the 5th to 95th percentile of the shown cells, so a few outliers at the edge do not wash out the rest. Endurance and Range are log-scaled so the edge of the envelope fades smoothly instead of as a thin noisy strip.

| Color | Meaning |
| --- | --- |
| Red to indigo ramp | Level flight holds here; color = the chosen metric |
| Teal | Level flight holds, but there is no cruise figure: idle thrust already beats drag, or no fuel these engines can burn |
| Grey | Drag exceeds available thrust |
| Off-white | Heat wall: even with engines held at their temperature limit, thrust cannot hold this speed |
| Black | Cannot trim (no AoA gives enough lift), or hidden by Cleanup as an isolated island |
| Near-black (charcoal) | Not evaluated yet (mid-sweep) |
| Ramp color, warm tint | Heat-limited: flyable, but an engine runs a reduced thrust limiter to stay under temperature |
| Ramp color, dimmed (Combined map) | Turbojets shut off to avoid overheating; flying on ramjets alone |

### Hover tooltip

The envelope tooltip gives Mach, true airspeed and altitude, then thrust available, drag, AoA, L/D, maximum climb rate at that speed, engine temperature as a percent of its limit, and for a cruise cell the throttle needed, fuel flow, endurance (hours) and range (km). Infeasible cells say why: not enough lift, drag over thrust (with the shortfall in kN), or heat wall.

Every tooltip ends with a block for that altitude row: **Top speed** and **Min level speed**, interpolated to where thrust equals drag rather than snapped to the grid. Markers on those lines:

- `+` still flying at the fastest speed swept, so the real top speed is higher
- `−` still flying at the slowest speed swept
- `(stall)` the slow edge is a lift limit, not a thrust limit
- `(!)` the trim solve failed past this point, so top speed is a lower bound (details in KSP.log)

### Summary lines

Above each envelope map: **Ceiling**, **Top speed**, **Best endurance** and **Best range** for that engine type at the current fuel load. Below the zoom row, two notes appear when any map is clipped: raise the max altitude or max speed to see the real ceiling or top speed.

### Stability map

<img width="337" height="386" alt="Screenshot 2026-11-11 232224" src="https://github.com/user-attachments/assets/aaee220d-1ff0-42a5-9044-ad5dfcd06ae4" />

It just shows the stability tab results at each cell's speed and altitude, so you can get a quick overview of stability across various flight conditions. Each cell counts how many of 11 stability derivatives have the wrong sign there: **blue = none, through green and yellow, to red = all 11**. Cells outside the level-flight envelope keep their color but are dimmed, since the aircraft can pass through them but not hold them. Purple means the derivative solve errored (see KSP.log). The tooltip lists each out-of-range derivative with its value, expected sign, and the same explanation the Stability tab shows.

| Derivative | Expected sign | What it is |
| --- | --- | --- |
| Zw | < 0 | Heave damping: vertical force opposing vertical speed |
| Zu | < 0 | Lift change with forward speed |
| Mw | < 0 | Pitch static stability: nose-down moment from added AoA |
| Mq | < 0 | Pitch damping |
| MΔe | > 0 | Elevator effectiveness (sign as FAR defines it) |
| Yβ | < 0 | Side force opposing sideslip |
| Lβ | < 0 | Dihedral effect: roll away from sideslip |
| Lp | < 0 | Roll damping |
| Lr | > 0 | Roll from yaw rate |
| Nβ | > 0 | Weathercock (directional) stability |
| Nr | < 0 | Yaw damping |

## Controls and settings

Controls above the gap set up the sweep and need a Run to take effect; controls below it only change how finished maps are drawn and never re-sweep.

<img width="889" height="239" alt="Screenshot 2026-11-11 232420" src="https://github.com/user-attachments/assets/1e7c60ec-757c-4f11-9ecd-379e7fe18adb" />

### Sweep setup

| Control | What it does |
| --- | --- |
| Planet selector | Body whose atmosphere is swept. Changing it resets the altitude range. |
| Speed: Mach / m/s button | Switches the x-axis between Mach and true airspeed. The entered range is converted through sea-level sound speed so it covers about the same speeds. In m/s mode each cell's Mach comes from the local sound speed at its altitude. |
| Speed range (min → max) | Swept speed span. Must be above zero and increasing. Default Mach 0.15 to 2.5. |
| Altitude range (km) | Swept altitude span. Must be non-negative and increasing. Default 0 to 20 km, or the body's suggested ceiling. |
| Speed × Alt | Cell counts on each axis, 2 to 100 each. Default 12 × 10. Cost grows with the product. |
| Auto-recalc on shape change | Re-runs the sweep after each edit, once FAR finishes re-voxelizing and edits pause for 0.5 s. Any edit cancels a sweep in progress. |
| Multithread | Sweeps altitude rows in parallel. On by default; off runs serially, useful for comparing results or timings. |
| Cleanup | Display filter: hides isolated specks and islands cut off from the main envelope (spurious near-stall trims). Toggle it to see the raw grid; no re-sweep, and the cache stays raw. |
| Include stability | Adds the stability map to the sweep. Adds one derivative solve per cell. |
| Auto-fit: Max altitude / Max Mach | Before the real sweep, runs a hidden 10 × 10 probe over a wide range (up to half the atmosphere, Mach 15 or 5000 m/s) to find the envelope edge, then sets the max to that edge plus 15%. Your cell counts and other bounds are kept. |
| Run Sweep / Cancel | Starts the sweep, or stops it. Greyed out with the reason in orange when an input is invalid. Progress shows as cells done / total. |

### Display

| Control | What it does |
| --- | --- |
| History: ◄ ► | Steps through this craft's saved sweeps, showing time, part count and latest/older. Use it to compare before and after a change. |
| Clear History / Remove | Deletes every saved sweep for this craft, or just the one shown. |
| Color by | Endurance, Range, AoA, Throttle or Climb. Applies to every envelope map at once; the tooltip always shows all values. Teal no-cruise cells move onto the ramp under Climb. |
| Zoom: drag a box | Drag across any map to zoom all maps to that window (at least 2 × 2 cells). A plain click does not zoom. |
| Recolor to view | While zoomed, spreads the color ramp across only the visible cells for full local contrast. Off keeps the whole-map scale. |
| Reset | Clears the zoom. |
| Fuel slider | Picks the mass shown: empty, mid or full (the three swept masses), or anywhere between, interpolated. Summary lines and the stability dimming follow it. |
| Middle-click a cell | Writes a diagnostic for that envelope cell to KSP.log: forces, trim, thermal state and each engine's thrust and caps. |

Saved sweeps live in `GameData/FerramAerospaceResearch/PluginData/Heatmaps/` as `.farheat` files, one per run, newest 20 kept per craft. Files from an older, incompatible build are skipped.

## Workflows

### First look at a new design

1. Tick **Auto-fit: Max altitude** and **Max Mach**, leave the grid at 12 × 10, and press **Run Sweep**.
2. Read the summary line: ceiling, top speed, best endurance and best range.
3. Hover along the envelope's edges. The row block tells you whether each edge is a thrust limit or a stall `(stall)`.
4. If a clipped note appears, raise that max (or leave auto-fit on) and run again.
5. For a final picture, raise the grid to 30 × 25 or so. Cost scales with cells × 3 fuel masses × engine maps.

### Compare before and after a change

1. Run a sweep on the current design.
2. Make the change (wing area, engine, tail size). Either press Run again, or turn on **Auto-recalc** and let it re-sweep as you edit.
3. Step back and forth with **◄ ►** to compare. Each entry shows its part count and time.

### Find the best cruise point

1. Set **Color by: Range** and the Fuel slider to full.
2. Drag a box around the indigo/blue region and keep **Recolor to view** on, so the best few cells separate.
3. Hover the best cell for its speed, altitude, throttle and fuel flow. Switch to **Throttle** or **AoA** to check the margin around it.
4. Slide Fuel toward empty to see how the best point moves as fuel burns off; it usually climbs.

### Track down an instability

1. With Include stability on, look for warm cells on the stability map inside the bright (undimmed) region, where the aircraft actually cruises.
2. Hover one to see which derivatives are off, with their values.
3. Open the Stability tab at that Mach and altitude to dig in, fix the design, and re-sweep to confirm the warm patch is gone.

### Mixed propulsion (turbojet + ramjet)

The tab draws one envelope per engine type, turbojets first, plus a **Combined** map. On Combined, the dimmed band is where turbojets shut off to stay under temperature and ramjets carry the aircraft alone. A warm-tinted band means an engine is held back by its thermal limit. An off-white wall is a hard thermal ceiling on speed.

### In flight

A sweep run in the editor carries into flight; flight cannot run one. Open the FAR flight window and press **Heatmaps**.

- A white border marks the cell nearest your current Mach and altitude, with the map's prediction for it (sustainable, drag over thrust, or not enough lift).
- The map is interpolated to your live mass as fuel burns.
- With AtmosphereAutopilot installed, clicking a flyable cell sends its speed and altitude to AA as cruise targets. It never arms cruise.
- **Log prediction vs actual** writes measured drag, throttle and more next to the predicted cell to KSP.log. Drag and throttle are directly comparable in steady level flight; L/D is not, because flight and the sim resolve lift along different axes.
- If the craft name or part count doesn't match the sweep, a warning says to treat the map as unrelated.

## Caveats and troubleshooting

### What the map does not tell you

- **Steady level flight only.** Each cell is a trimmed, unaccelerated condition. Climb rate is the excess-power estimate at that speed, not a flown climb; turns and transients are not modelled.
- **Clean configuration.** The sweep runs with flaps up and spoilers retracted.
- **Three masses.** Empty, mid and full are solved; anything between on the Fuel slider (or in flight) is interpolated.
- **Ceiling is grid-quantized.** It is the highest altitude row with a flyable cell, so its precision is the row spacing. Top and minimum speeds are interpolated between cells and are finer.
- **Assumed heat wall.** After 3 heat-walled cells in a row, the rest of that row's high-speed tail is filled in as heat wall without solving. The tooltip says “Heat wall (assumed)”.
- **Stability is sign only.** A cell scores a derivative as wrong or right; it does not judge how strong it is or how the modes couple. Use the Stability and Simulation tabs for that.

### Common problems

| Symptom | Cause and fix |
| --- | --- |
| Run Sweep greyed out | FAR is still re-voxelizing, or an input is invalid (the reason shows in orange beside the button). |
| “Vehicle aerodynamics not ready yet” | Voxelization has not finished. Wait a moment and run again. |
| Only the stability map appears | SolverEngines/AJE is missing, or the craft has no usable engines. The envelope needs AJE. |
| Clipped-ceiling or clipped-top-speed note | The envelope reaches the edge of the swept range. Raise that max or turn on Auto-fit. |
| `(!)` on Top speed | The trim solve failed beyond the last flyable cell, so top speed is a lower bound. Middle-click the cell and check KSP.log. |
| Purple stability cells | The derivative solve errored there; the cause is in KSP.log. |
| Grey or white specks outside the envelope | Spurious near-stall trims. Turn **Cleanup** on to hide them. |
| Saved map does not load for a craft | Auto-load matches craft name and part count. After adding or removing parts, older sweeps are still in the ◄ ► history. |
| Sweep stopped on its own | Editing the craft cancels a running sweep. Run again, or use Auto-recalc. |
| Sweep is slow | Cost is cells × 3 masses × engine maps, plus one stability solve per cell. Lower the grid, keep Multithread on, or turn off Include stability while iterating. |
