# Pole Load Calculator

Web app for calculating horizontal forces and bending moments on a pole
carrying several levels of dead-end conductors attached on up to four
sides of the pole. All units are **kg** and **m**.

## Features

- Multiple conductor levels (sections) — add or remove freely.
- Up to four dead-end sides per level (0°, 90°, 180°, 270° in plan view),
  each with its own conductor type, number of conductors, span, sag and
  line angle.
- Conductor data (diameter, unit weight) stored in a SQLite database
  (`conductors.db`), pre-seeded with common AAC / ACSR / SAC sizes.
- Pole data (size, height over ground, width at top, width at ground line,
  drag coefficient) stored in the same database (`poles` table), pre-seeded
  with standard concrete pole sizes (8–22 m). Selecting a pole size fills
  the pole fields, which stay editable ("Custom").
- Pole strength (moment capacity at the ground line) about two axes:
  X-X (`strength_kg_m`, the S1–S3 axis, resisting forces toward S2/S4) and
  Y-Y (`strength_y_kg_m`, the S2–S4 axis, resisting forces toward S1/S3).
  Y-Y equals X-X except for the 12 m (2,900 kg·m), 14 m (4,500 kg·m) and
  22 m (11,000 kg·m) concrete poles. The check
  is biaxial: `√((M_xx/C_xx)² + (M_yy/C_yy)²) ≤ 100 %`, with capacities
  multiplied by the number of poles.
- New conductors and poles can be added to the database through
  `POST /api/conductors` and `POST /api/poles`. Names must be unique.
  The page also has a **Database** card (*+ Add conductor* / *+ Add pole*),
  currently hidden: remove `hidden` from `#database-card` in
  `templates/index.html` to show it.
  The pole form starts from the values in the Pole card; through the API,
  `strength_y_kg_m` defaults to `strength_kg_m` when left out.
- Wind pressure (kg/m²) and wind angle applied globally.
- Wind load on the pole shaft itself: number of poles, height above ground,
  width at top / at ground line and drag coefficient. The force is
  `n · Cd · P · height · (width_top + width_ground)/2`, applied at the
  centroid height of the trapezoidal projected area and included in the
  force and moment totals.
- Interactive 3D view (three.js, loaded from a CDN, so it needs internet
  access) of the pole, crossarms and sagging conductors on every level. It
  redraws as you edit the inputs; after **Calculate** it also shows the
  resultant force arrow per level and the wind force on the pole. Spans
  are shortened to 2.5 × pole height by default; tick *Full span length*
  to draw them to scale.

## Calculation method

For each enabled conductor side:

1. **Wind load per metre** normal to the conductor axis
   `p = P · d · |sin(wind angle − conductor direction)|`
2. **Resultant unit weight** (vertical weight + horizontal wind)
   `w_r = √(w² + p²)`
3. **Dead-end tension** per conductor (parabolic approximation)
   `T = w_r · span² / (8 · sag)`
4. **Forces on the pole**
   - tension pull `n·T` along the conductor direction,
   - wind force `n·p·span/2` perpendicular to the conductor (wind span = half span),
   - vertical load `n·w·span/2` (weight span = half span).
5. All horizontal forces are summed as vectors per level and for the whole
   pole. Bending moment at the ground line is `Σ (horizontal force × attachment height)`,
   summed vectorially.

## Run

```powershell
pip install -r requirements.txt
python app.py
```

Then open http://127.0.0.1:5000

The conductor database is created and seeded automatically on first run.
To add conductors, edit the `conductors` table in `conductors.db`
(columns: `name`, `diameter_mm`, `weight_kg_per_m`) or extend
`SEED_CONDUCTORS` in `app.py` before deleting the database file.
