# Transformation coefficients

## Choose the right file

| JSON file | Inputs | CSST targets | Total polynomial degree |
|---|---|---|---:|
| [csst_1color_coeff_av_corrected.json](csst_1color_coeff_av_corrected.json) | Gaia or PS1, one color | All nine bands | 3 |
| [csst_2color_coeff_av_corrected.json](csst_2color_coeff_av_corrected.json) | Gaia or PS1, two colors | NUV, u, v | 3 |
| [csst_3color_coeff_av_corrected.json](csst_3color_coeff_av_corrected.json) | PS1, three colors | NUV, u, v | 3 |
| [csst_4color_coeff_av_corrected.json](csst_4color_coeff_av_corrected.json) | PS1, four colors | NUV, u, v | 3 |

The number in each filename counts **colors**, not polynomial degree. All four files use total degree three, with 3, 9, 19 and 34 nonconstant terms respectively, plus one intercept. The one-color JSON gives the forward relations in [Table 1](../Table1_in_paper.txt) at higher precision.

Use the JSON files for catalog predictions. For the comparison in [Fig. 11](../Fig11_multicolor_checking.ascii), we refitted all models, including the single-color baseline, to the same 2,357,187 stars without residual clipping. The table reports scatter on that fitting sample. Applying the catalog coefficients can give different results, particularly for the three-color PS1 model. The four-color PS1 model was not part of this comparison.

## Prepare the photometry

1. Start with AB magnitudes. For **catalog Gaia** photometry, use `m_AB = m_Vega + (ZP_AB − ZP_Vega)`. In [GaiaEDR3_zeroPoints.dat](GaiaEDR3_zeroPoints.dat) the offsets are **+0.113678 (G), +0.015413 (BP), +0.356088 (RP)** mag. In the first two rows the columns are zero point and its quoted uncertainty for G, BP and RP, followed by the system label; the last row gives the three differences. Skip this conversion for PS1 AB or for Gaia values already on this AB scale, including the [CALSPEC FITS table](../data/README.md).
2. For every input band use `m0 = m_AB − k_band * A_V`, where [filter_extinction.json](filter_extinction.json) stores `k_band = A_band/A_V` under `coefficients`. Use the full-precision values in this JSON rather than the rounded passband summary. An input such as `app_ps1_g` and the CSST target `g` are **different keys**. Additional survey keys in the extinction file do not denote additional fitted systems.
3. Compute colors from these dereddened magnitudes and add the fitted color term to the dereddened reference magnitude. For an apparent CSST prediction, add `k_target * A_V` to the result.

| Input system | Colors in file order (use as many as the model specifies) | Reference band for the one-color model |
|---|---|---|
| `gaia3` | BP−RP; G−RP | G for NUV, u, v, g, r, i, z; BP for WV; RP for WI |
| `ps1` | g−r; r−i; i−z; z−y | g for NUV, u, v, g, WV; r for r; i for i and WI; z for z |

The mock sample was selected using dereddened Gaia photometry: `18 < G < 20`, `0.2 ≤ BP−RP ≤ 1.2` and an absolute offset from the fitted Gaia stellar locus below 0.005 mag. For single-color predictions, use the fit interval stored in the relevant system block: **0.2–1.2 mag for Gaia BP−RP** or **0.2–1.0 mag for PS1 g−r**. Multicolor fits have their own limits.

## JSON keys and polynomial evaluation

All four files use `schema_version: 4`, `method: polynomial` and `mode: av_corrected`. Select the system block and target band (lowercase, e.g. `wv`).

- `color_pairs[j] = [a,b]` defines `C[j] = m0[a] − m0[b]`. Standardize each color as `z[j] = (C[j] − color_mean[j]) / color_scale[j]`. For each of `color_mean`, `color_scale`, `color_min` and `color_max`, look first in the **target-band record**, then in the **system record**. For example, Gaia two-color upper limits are stored at system level, but its lower limits are band-specific. The one-color model uses mean zero and scale one.
- `powers[i][j]` is the exponent of standardized color `j` in term `i`. The entry `coefficients[band]` holds `reference_band`, `intercept` and the ordered array `coef`. Compute `m_target,0 = m_ref,0 + intercept + sum_i(coef[i] * product_j(z[j] ** powers[i][j]))`. The intercept is separate.
- `color_min` and `color_max` refer to **unstandardized dereddened colors** in `color_pairs` order. For example, the three-color PS1 model for **NUV** covers approximately 0.16642–0.99791 in g−r, 0.01688–0.41268 in r−i and −0.04352–0.19328 in i−z (mag). Use the unrounded limits for the target band in code. These are marginal ranges; the sample need not cover every combination of colors within them.

## Worked examples: PS1 to CSST g and NUV

Run from the **repository root** with Python 3.8 or later. Inputs and outputs in these examples are **dereddened AB magnitudes**. The multicolor example applies the stored bounds before standardizing the colors.

```python
import json
from math import prod
from pathlib import Path

def predict0(n_colors, survey, target, m0):
    path = Path("coefficients") / f"csst_{n_colors}color_coeff_av_corrected.json"
    model = json.loads(path.read_text())
    system = model[survey]
    band = system["coefficients"][target]
    def field(key):
        return band.get(key, system.get(key))
    colors = [m0[a] - m0[b] for a, b in system["color_pairs"]]
    lo, hi = field("color_min"), field("color_max")
    if lo is not None and hi is not None:
        if not all(a <= c <= b for a, c, b in zip(lo, colors, hi)):
            raise ValueError("Input color outside the stored range for this band")
    z = [(c - mu) / s for c, mu, s in zip(colors, field("color_mean"), field("color_scale"))]
    dm = band["intercept"] + sum(a * prod(v**e for v, e in zip(z, p))
                                 for a, p in zip(band["coef"], model["powers"]))
    return m0[band["reference_band"]] + dm

m0 = {"app_ps1_g": 19.0, "app_ps1_r": 18.5, "app_ps1_i": 18.32, "app_ps1_z": 18.26}
print(f"{predict0(1, 'ps1', 'g', m0):.6f}")   # 19.073942 mag
print(f"{predict0(3, 'ps1', 'nuv', m0):.6f}")  # 21.755319 mag
```

For a reverse transformation use the appropriate `CSST_to_Gaia` or `CSST_to_PS1` row of Table 1, with dereddened CSST g−r as the input color. These are independent fits, not algebraic inverses.
