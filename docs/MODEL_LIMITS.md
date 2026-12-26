# Model limits — LAB 29 Railway Engineering & Train Dynamics Lab

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

**ملخص عربي: تعليمي فقط، النماذج المبسطة موسومة داخل الصفحة، وليس تصميم إشارات أو سكة ولا شهادة سلامة.

Educational only: not signalling design, track/alignment design, certified braking calculation, or safety certification. No substitute for real vehicle/track data and approved standards.**

## Section 1 — Traction & Davis resistance
- Davis R = A + B·V + C·V² with V in km/h and user-entered coefficients; defaults are an educational example, not a specific real train. Coefficients are train-, speed- and condition-specific.
- Curve resistance is a **labelled simplified approximation**: specific resistance ≈ 600/R newtons per kN of weight (R in metres). Real curve resistance depends on vehicle design, wheel/rail profiles, gauge widening, lubrication and speed.
- Gradient resistance m·g·(grade/1000) uses the small-angle approximation (negligible for ordinary railway grades; ~2% at the extreme permitted 200‰, where normal-force cosθ effects are also ignored).
- Adhesion limit μ·m_adhesive·g assumes constant μ; real adhesion varies with rail contamination, weather, speed and slip control.
- Acceleration = (min(available TE, adhesion limit) − total resistance) / total mass. Equivalent rotating mass is excluded, so real acceleration is lower.
- Power is steady-state at the entered speed; no motor torque/power curves, gearing, or thermal limits.

## Section 2 — Braking
- **Labelled constant-deceleration model**: reaction/build-up time at full speed, then constant effective deceleration a_eff = a_brake + g·grade/1000. No gradual brake-force build-up, aerodynamic/rolling resistance, rotating mass, brake blending, or adhesion variation.
- If a_eff ≤ 0 the model honestly reports that the train does not stop; no finite distance is invented.
- Required adhesion μ ≈ a_brake/g assumes all axles braked with evenly distributed braking.

## Section 3 — Curve & cant
- **Labelled approximation** h_eq ≈ gauge·v²/(g·R) using the entered gauge as wheel-contact spacing; standards use rail-centre spacing (~1500 mm for standard gauge), so values differ slightly from standards-based calculations.
- No transition curves, vehicle suspension/tilt, ride comfort, wheel–rail forces, or vehicle-specific deficiency limits. Concepts related to EN 13803, educational only.

## Section 4 — Headway & capacity
- **Labelled simplified separation model on level track** (no gradient correction): block distance = v·t_reaction + v²/(2a) + train length + margin; headway = block distance / v + dwell; capacity = 3600/headway.
- No fixed/moving-block signalling logic, route setting, station departure acceleration, timetable margins, or mixed-traffic effects. Theoretical educational capacity only.

## Section 5 — Journey energy
- Explicit single-balance accounting: net mechanical work W = mean-resistance work + signed potential-energy change; traction input = max(W,0)/efficiency; regenerated = recovery fraction × max(−W,0) (excess potential beyond resistance only); net = traction − regenerated.
- Intermediate acceleration/braking kinetic-energy throughput is explicitly excluded, as are intermediate stops, auxiliary loads, and network receptivity limits. Cumulative curve is a **labelled linear model**.

## Section 6 — Speed-profile CSV
- Strict validation (header, two columns, decimal/scientific numerals, no quoting, strictly increasing non-negative time, speed 0–400 km/h, 3–20000 rows, 5 MB).
- Distance by trapezoidal integration; acceleration by finite differences (noise-sensitive); stop = ≤0.5 km/h after moving above 0.5 km/h.
- The built-in sample is **synthetic and labelled**; it is not a real train measurement. Raw CSV stays on the user's device.
