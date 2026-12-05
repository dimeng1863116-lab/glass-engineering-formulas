# Glass Engineering Formulas — Cheat Sheet

A compact, worked reference for the glass calculations that come up again and again:
pane weight, safe load and deflection, minimum thickness, and centre-of-glass U-value (Ug).
Formulas follow **EN 16612** (design strength), **JGJ 113-2015** (Chinese glazing code) and
**EN 673** (thermal transmittance of glazing). Every number below is computed with the same
formulas the linked calculators use, so you can check any line by hand.

> Planning reference only — not a structural design basis. Formal design must follow
> ASTM E1300 / EN 16612 / JGJ 113 / local codes and be checked by a professional.

## Contents

- [1. Glass weight](#1-glass-weight)
- [2. Design strength (EN 16612)](#2-design-strength-en-16612)
- [3. Plate bending: stress and deflection](#3-plate-bending-stress-and-deflection)
- [4. JGJ 113-2015 strength and checks](#4-jgj-113-2015-strength-and-checks)
- [5. Minimum thickness selection](#5-minimum-thickness-selection)
- [6. Centre-of-glass U-value Ug (EN 673)](#6-centre-of-glass-u-value-ug-en-673)
- [7. Worked examples](#7-worked-examples)

---

## 1. Glass weight

Float glass density ≈ 2,500 kg/m³, so 1 m² of 1 mm glass weighs 2.5 kg.

```
weight (kg)        = area (m²) × thickness (mm) × 2.5
weight (lbs/ft²)   = thickness (in) × 13.01
1 kg/m²            = 0.2048 lbs/ft²        1 lbs/ft² = 4.882 kg/m²
```

- **Tempered glass weighs the same as float** — tempering changes strength, not density.
- **Laminated:** add the PVB interlayer, ≈ 1.07 kg/m² per mm (0.81 kg/m² for a 0.76 mm layer).
  A 6+6 laminate with 0.76 mm PVB: 30.81 kg/m², vs 30 kg/m² for a 12 mm monolithic pane.
- **Insulating glass (IGU):** add the panes; the gas gap weighs nothing.
  6+12A+6 at 1200×1500 mm: 1.8 m² × 12 mm × 2.5 = **54 kg**.

| Thickness | kg/m² | lbs/ft² |
|---:|---:|---:|
| 3 mm | 7.50 | 1.54 |
| 4 mm | 10.00 | 2.05 |
| 5 mm | 12.50 | 2.56 |
| 6 mm (1/4") | 15.00 | 3.07 |
| 8 mm | 20.00 | 4.10 |
| 10 mm (3/8") | 25.00 | 5.12 |
| 12 mm (1/2") | 30.00 | 6.15 |
| 19 mm (3/4") | 47.50 | 9.73 |

→ Calculator: [Glass Weight Calculator](https://www.dmtoolstudio.com/tools/glass-weight/) (mm/in, kg/lbs, laminated & IGU presets)

## 2. Design strength (EN 16612)

Glass gets weaker the longer a load stays on it. EN 16612 folds load duration into the
design strength:

```
f_g;d = k_mod · 45 / 1.8                     (annealed)
f_g;d = k_mod · 45 / 1.8 + (f_b;k − 45) / 1.2   (heat-strengthened / fully tempered)
```

`f_b;k` = 70 MPa (heat-strengthened), 120 MPa (fully tempered).
`k_mod` depends on load duration: **1.0** for a 3-second gust, **0.74** for 10-minute wind,
**0.29** for long-term (permanent) load.

| Glass type | 3 s gust | 10-min wind | Long-term |
|---|---:|---:|---:|
| Annealed | 25.0 MPa | 18.5 MPa | 7.25 MPa |
| Heat-strengthened | 45.8 MPa | 39.4 MPa | 28.1 MPa |
| Fully tempered | 87.5 MPa | 81.0 MPa | 69.8 MPa |

Note the trap: tempering multiplies *strength* by up to ~9.6×, but stiffness (E ≈ 70 GPa)
does not change — thin or long-span tempered panes are usually governed by deflection, not stress.

## 3. Plate bending: stress and deflection

Linear plate theory, E = 70 GPa, ν = 0.23 (EN). `q` = uniform load, `t` = thickness,
`b` = short side, `L` = span.

**Four-edge support** (Timoshenko plate coefficients):

```
σ_max = β · q · b² / t²
w_max = α · q · b⁴ / D,     D = E · t³ / (12 · (1 − ν²))
```

| a/b | 1.0 | 1.2 | 1.4 | 1.6 | 1.8 | 2.0 | 2.5 | 3.0 | ≥ 4 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| β | 0.287 | 0.376 | 0.453 | 0.517 | 0.568 | 0.610 | 0.676 | 0.713 | 0.750 |
| α | 0.0443 | 0.0616 | 0.0770 | 0.0906 | 0.1017 | 0.1106 | 0.1245 | 0.1336 | 0.1422 |

**Two-edge support** (strip model):

```
σ_max = 0.75 · q · L² / t²
w_max = 5 · q · L⁴ / (32 · E · t³)
```

**Cantilever** (one edge fixed):

```
σ_max = 3 · q · L² / t²
w_max = 1.5 · q · L⁴ / (E · t³)
```

**Mid-span point load** on a two-edge strip (P spread over foot width c):

```
σ_max = 1.5 · (P / c) · L / t²
w_max = (P / c) · L³ / (4 · E · t³)
```

The safe load is the smaller of the stress-governed load (σ = f_g;d) and the
deflection-governed load (w = span / limit, e.g. L/100). Self-weight is *not* included —
for horizontal panes, subtract it from the allowable load.

→ Calculator: [Glass Load Calculator](https://www.dmtoolstudio.com/tools/glass-load/) (EN 16612 + JGJ 113, capacity & check modes)

## 4. JGJ 113-2015 strength and checks

Design strength:

```
f_g = C1 · C2 · C3 · C4 · f0,     f0 = 28 MPa
```

- `C1` glass type: annealed 1.0, heat-strengthened 2.0, fully tempered 3.0 → 28 / 56 / 84 MPa
- `C2` position: middle 1.0, edge 0.8, end 0.7
- `C3` duration: short-term 1.0; long-term 0.31 (annealed) / 0.50 (HS, FT)
- `C4` thickness: t ≥ 20 mm → 0.70; t ≥ 15 mm → 0.85; else 1.00

Checks use two different loads: **stress** against the design load `w`, **deflection**
against the standard load `w_k = w / 1.4` (1.4 = wind load factor), with the deflection
limit fixed at **L/60**. Stiffness E = 72 GPa, ν = 0.20.

EN vs JGJ at a glance: short-term strengths are close (FT 87.5 vs 84 MPa), but JGJ is far
more conservative long-term (FT 69.8 vs 42 MPa) and fixes the deflection limit.

## 5. Minimum thickness selection

Invert the load calculation: for each stock thickness (3, 4, 5, 6, 8, 10, 12, 15, 19 mm)
run both checks and take the smallest size that passes stress *and* deflection.

Minimum stock thickness, 2-edge fully tempered shelf, long-term load, L/100 (EN 16612):

| Span | 1.0 kPa | 2.0 kPa | 4.0 kPa |
|---|---:|---:|---:|
| 600 mm | 4 mm* | 5 mm* | 6 mm |
| 800 mm | 5 mm* | 8 mm | 8 mm |
| 1000 mm | 8 mm | 8 mm | 10 mm |
| 1200 mm | 8 mm | 10 mm | 12 mm |

\* In practice 6 mm is the usual minimum for safety shelves even on short spans.
1.0 kPa ≈ 102 kg/m² ≈ 21 psf. Deflection governs every cell above.

Minimum stock thickness, 4-edge annealed window pane, 10-minute wind, L/100:

| Pane size | 1.0 kPa | 1.5 kPa | 2.0 kPa |
|---|---:|---:|---:|
| 1000 × 1000 mm | 5 mm | 5 mm | 6 mm |
| 1500 × 1000 mm | 6 mm | 8 mm | 8 mm |
| 2000 × 1200 mm | 8 mm | 8 mm | 10 mm |

→ Calculator: [Glass Thickness Calculator](https://www.dmtoolstudio.com/tools/glass-thickness/) (per-thickness pass/fail table)

## 6. Centre-of-glass U-value Ug (EN 673)

```
Ug = 1 / Rt
Rt = 1/he + Σ(d_glass / λ_glass) + Σ(1/hs) + 1/hi
```

he = 23, hi = 8 W/m²K (Rse = 0.043, Rsi = 0.125 m²K/W); λ_glass = 1.0 W/mK.
Each cavity: `hs = hr + hg`.

**Radiation** — the term that dominates an uncoated cavity:

```
hr = 4σTm³ / (1/ε1 + 1/ε2 − 1),   σ = 5.67e-8, Tm = 283 K → numerator ≈ 5.14
```

Uncoated glass ε = 0.837 → hr = 3.70. One soft Low-E coat (ε ≈ 0.05) → hr = 0.25.
That single change is why coating a 4-16-4 air unit takes Ug from 2.74 to 1.40 —
and why gas fill only starts to matter once a coating is present.

**Gas conduction/convection:**

```
hg = Nu · λ_gas / s,   Nu = 0.035 · (Gr · Pr)^0.38  (vertical glazing, floor 1)
Gr = 9.81 · s³ · ΔT · ρ² / (Tm · μ²),   Pr = μc / λ
```

| Gas | ρ (kg/m³) | μ (Pa·s) | λ (W/mK) | c (J/kgK) |
|---|---:|---:|---:|---:|
| Air | 1.232 | 1.761e-5 | 0.02496 | 1008 |
| Argon | 1.699 | 2.164e-5 | 0.01684 | 519 |
| Krypton | 3.560 | 2.339e-5 | 0.00900 | 245 |

Total ΔT = 15 K; with two cavities, split ΔT in proportion to resistance and iterate
(EN 673 Annex A). Wider is not always better: past the optimum (≈16 mm for argon,
≈10 mm for krypton) Nu climbs above 1 and convection eats the gain.

Reference Ug values (W/m²K):

| Makeup | Gas | Coating | Ug | US U-factor |
|---|---|---|---:|---:|
| Single 4 mm | — | — | 5.80 | 1.02 |
| 4-16-4 | Air | None | 2.74 | 0.48 |
| 4-16-4 | Air | Soft Low-E | 1.40 | 0.25 |
| 4-12-4 | Argon | Soft Low-E | 1.28 | 0.23 |
| 4-16-4 | Argon | Soft Low-E | 1.13 | 0.20 |
| 4-20-4 | Argon | Soft Low-E | 1.16 | 0.20 |
| 4-12-4 | Krypton | Soft Low-E | 1.01 | 0.18 |
| 4-12-4-12-4 | Argon | Two soft | 0.72 | 0.13 |
| 4-16-4-16-4 | Argon | Two soft | 0.58 | 0.10 |

US conversion: U-factor = Ug × 0.17611 Btu/(h·ft²·°F); R-value = 5.67826 / Ug.
Ug is glass-only (centre of pane); whole-window Uw is typically 0.2–0.5 worse.

→ Calculator: [Glass U-Value Calculator](https://www.dmtoolstudio.com/tools/glass-uvalue/) (EN 673, per-layer resistance breakdown)

## 7. Worked examples

**Window pane, capacity.** 1500×1000 mm, 8 mm annealed, 4-edge, 10-minute wind, L/100.
Stress-governed load 2.44 kPa; deflection-governed 4.08 kPa → safe load **2.44 kPa**
(stress governs), total ≈ 372 kg over the pane, equivalent wind ≈ 227 km/h.
Same pane in fully tempered: **4.08 kPa** — deflection governs, because tempering
adds strength, not stiffness.

**Shelf, thickness pick.** 800×300 mm shelf, fully tempered, long-term, 4.0 kPa.
6 mm fails on deflection (212% of L/100); 8 mm passes (89%) → **minimum 8 mm**.
Gross capacity of the 10 mm shelf: 214 kg; minus 6.0 kg self-weight → 208 kg net.

**IGU, U-value.** 4-16-4, argon, one soft Low-E coat: Gr = 13,128, Pr = 0.667,
Nu = 1.10, hg = 1.16, hr = 0.25, hs = 1.41, R_cavity = 0.707 (80% of the total),
Rt = 0.884 → **Ug = 1.13 W/m²K** (US U-factor 0.20, R-5.0).

---

More browser-local engineering calculators (no sign-up, no upload):
[DM Tool Studio](https://www.dmtoolstudio.com/) — glass weight, load, thickness and
U-value tools above, plus a cutting-stock optimizer for profile/bar nesting.

*Corrections welcome — open an issue with your hand calculation.*
