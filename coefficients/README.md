# Transformation coefficients

## Choose the right file

| JSON file | Inputs | CSST targets | Total polynomial degree |
|---|---|---|---:|
| [csst_1color_coeff_av_corrected.json](csst_1color_coeff_av_corrected.json) | Gaia or PS1, one color | All nine bands | 3 |
| [csst_2color_polynomial_coefficients.json](csst_2color_polynomial_coefficients.json) | Gaia or PS1, two colors | NUV, u, v | 5 |
| [csst_3color_polynomial_coefficients.json](csst_3color_polynomial_coefficients.json) | PS1, three colors | NUV, u, v | 5 |
| [csst_4color_polynomial_coefficients.json](csst_4color_polynomial_coefficients.json) | PS1, four colors | NUV, u, v | 5 |

The number in each filename counts **colors**, not polynomial degree. The highest degree is `max(sum(p) for p in powers)`. The one-color JSON contains the forward relations in [Table 1](../Table1_in_paper.txt) at higher precision. The other three JSONs have 20, 55 and 125 nonconstant terms, respectively. They do not supply the cubic multicolor fits used for the [Fig. 12 comparison](../Fig12_multicolor_checking.ascii). Dropping their fourth- and fifth-degree terms does not recover a cubic fit.

## Prepare the photometry

1. Start with AB magnitudes. For **catalog Gaia** photometry, use `m_AB = m_Vega + (ZP_AB − ZP_Vega)`. In [GaiaEDR3_zeroPoints.dat](GaiaEDR3_zeroPoints.dat) the offsets are **+0.113678 (G), +0.015413 (BP), +0.356088 (RP)** mag. In the first two rows the columns are zero point and its quoted uncertainty for G, BP and RP, followed by the system label; the last row gives the three differences. Skip this conversion for PS1 AB or for Gaia values already on this AB scale, including the [CALSPEC FITS table](../data/README.md).
2. For every input band use `m0 = m_AB − k_band * A_V`, where [filter_extinction.json](filter_extinction.json) stores `k_band = A_band/A_V` under `coefficients`. Use the full-precision values in this JSON rather than the rounded passband summary. An input such as `app_ps1_g` and the CSST target `g` are **different keys**. Additional survey keys in the extinction file do not denote additional fitted systems.
3. Compute colors from these dereddened magnitudes and add the fitted color term to the dereddened reference magnitude. For an apparent CSST prediction, add `k_target * A_V` to the result.

| Input system | Colors in file order (use as many as the model specifies) | Reference band for the one-color model |
|---|---|---|
| `gaia3` | BP−RP; G−RP | G for NUV, u, v, g, r, i, z; BP for WV; RP for WI |
| `ps1` | g−r; r−i; i−z; z−y | g for NUV, u, v, g, WV; r for r; i for i and WI; z for z |

For orientation, the paper selected mock stars with dereddened Gaia G between 18 and 20 mag, BP−RP between 0.2 and 1.2 mag, and absolute displacement from the fitted Gaia stellar locus below 0.005 mag. The Gaia color cut is a sample-selection criterion, not a numerical limit on PS1 g−r or on the other PS1 colors.

## JSON keys and polynomial evaluation

All four files use `schema_version: 4`, `method: polynomial` and `mode: av_corrected`. Select the system block and target band (lowercase, e.g. `wv`).

- `color_pairs[j] = [a,b]` defines `C[j] = m0[a] − m0[b]`. Standardize each color as `z[j] = (C[j] − color_mean[j]) / color_scale[j]`. The single-color model uses mean zero and scale one.
- `powers[i][j]` is the exponent of standardized color `j` in term `i`. The entry `coefficients[band]` holds `reference_band`, `intercept` and the ordered array `coef`. Compute `m_target,0 = m_ref,0 + intercept + sum_i(coef[i] * product_j(z[j] ** powers[i][j]))`. The intercept is separate.
- `color_min` and `color_max`, where given, refer to **unstandardized dereddened colors** in `color_pairs` order. These are marginal limits for that file, not coverage of every color combination. For example, the three-color PS1 file records g−r ≈ 0.1571–1.0012, r−i ≈ 0.0158–0.4240 and i−z ≈ −0.0466–0.2051 mag. These are not the validity ranges of the Fig. 12 cubic models. Bounds are `null` in the one-color file: consult the stellar selection and color ranges in the paper rather than treating `null` as permission to extrapolate.

## Worked example: PS1 to CSST g

Run from the **repository root** with Python 3. The input values here are illustrative **dereddened PS1 AB magnitudes**, so the output is dereddened too. The polynomial evaluation also works for a multicolor JSON if all of its required inputs are supplied.

```python
import json
from math import prod
from pathlib import Path

model = json.loads(Path("coefficients/csst_1color_coeff_av_corrected.json").read_text())
system = model["ps1"]
m0 = {"app_ps1_g": 19.0, "app_ps1_r": 18.5}
color = [m0[a] - m0[b] for a, b in system["color_pairs"]]
z = [(c - mu) / s for c, mu, s in zip(color, system["color_mean"], system["color_scale"])]
band = system["coefficients"]["g"]
dm = band["intercept"] + sum(
    a * prod(v ** e for v, e in zip(z, p))
    for a, p in zip(band["coef"], model["powers"])
)
print(f"{m0[band['reference_band']] + dm:.6f}")  # 19.073942 mag
```

For a reverse transformation use the appropriate `CSST_to_Gaia` or `CSST_to_PS1` row of Table 1, with dereddened CSST g−r as the input color. These are independent fits, not algebraic inverses.
