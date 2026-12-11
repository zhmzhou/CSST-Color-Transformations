# System response curves

This directory contains 17 photon-counting system response curves. Each is a whitespace-delimited table with two numeric columns: wavelength in **ångströms** and **dimensionless throughput**. The sampled wavelength interval includes filter wings and is not a band-width definition.

| System | Files | Bands and conventions |
|---|---|---|
| CSST | [CSST20260422/](CSST20260422/README.md) | NUV, u, v, g, r, i, z, WV, WI. Total instrument response for the named release. |
| Gaia DR3 | `GAIA_GAIA3.G.dat`, `GAIA_GAIA3.Gbp.dat`, `GAIA_GAIA3.Grp.dat` | Effective G, BP and RP responses. See the [ESA passband documentation](https://www.cosmos.esa.int/web/gaia/dr3-passbands). The adopted Vega and AB zero points are in [coefficients/](../coefficients/README.md). |
| PS1 | `PAN-STARRS_PS1.<band>.dat` | g, r, i, z, y system responses including atmospheric transmission at the adopted airmass of 1.2. Do not multiply by a second atmospheric transmission curve. See [PS1 filter properties](https://outerspace.stsci.edu/spaces/PANSTARRS/pages/298812303/PS1+Filter+properties). |

[Throughput2026.png](Throughput2026.png) compares the curves. In [filter_parameters.txt](filter_parameters.txt), `effwave_Angstrom` is the **pivot wavelength**, not a source-dependent effective wavelength. It is defined as `sqrt(∫λ T(λ) dλ / ∫T(λ)/λ dλ)`. The `extinction` column is the adopted band extinction ratio `A_band/A_V`, rounded for display. For corrections, use [filter_extinction.json](../coefficients/filter_extinction.json).

## Example: read a response and compute its pivot

From the repository root, using NumPy and SciPy:

```python
import numpy as np
from scipy.integrate import trapezoid

wave, t = np.loadtxt("passband/CSST20260422/v_throughput.txt", unpack=True)
t = np.maximum(t, 0.0)  # remove small nonphysical negative values in the tabulation
pivot = (trapezoid(wave*t, wave) / trapezoid(t/wave, wave))**0.5
print(f"{pivot:.0f} Å")
```

When integrating a spectrum in flux density per unit wavelength, photon counts are proportional to `∫ f_λ(λ) T(λ) λ dλ`. Use a common wavelength unit, preserve in-band sampling and check spectral coverage. Normalizing a curve to its peak is useful for plotting, but loses its absolute throughput.
