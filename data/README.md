# CALSPEC synthetic photometry

[calspec_mag_CSST20260422.fits](calspec_mag_CSST20260422.fits) contains synthetic **AB** magnitudes from CALSPEC stellar spectral energy distributions (SEDs), including Gaia magnitudes on the AB rather than catalog Vega scale. The binary table in HDU 1 has **159 records and 83 columns**. This is the parent photometry catalog: it includes stars and bands that do not enter the paper's external comparison. It does not contain the fitted predictions, final sample membership or per-star transformation residuals.

## Which columns to read

| Field(s) | Meaning |
|---|---|
| `star_name`, `file_prefix`, `sp_type`, `ra_deg`, `dec_deg` | Star and file identifiers, spectral type and sky position. Use `file_prefix` to distinguish records; display names are not all unique. |
| `mark`, `sed_source`, `sed_status`, `sed_sha256` | Catalog grouping (the `MARK1`/`MARK2` header cards describe STIS coverage), adopted SED source and processing provenance. The `file` column is an original processing path, not a portable link to a spectrum. |
| `wave_min_A`, `wave_max_A`, `model_file`, `Teff`, `logg`, `logz`, `EBV`, `Rv` | SED wavelength limits in Å and stellar/model metadata where provided. Missing values are not zeros. |
| `app_CSST_<band>`, `app_PS1_<band>`, `app_Gaia3_<band>` | Directly synthesized magnitudes (mag), not dereddened transformation outputs. Example keys: `app_CSST_nuv`, `app_CSST_WV`, `app_PS1_g`, `app_Gaia3_BP`. |
| `*_coverage`, `*_flag` | Fraction of passband weight covered by the SED and the **band-specific** synthesis status. For Gaia the auxiliary fields use a different prefix, e.g. `Gaia_BP_AB_coverage` and `Gaia_BP_AB_flag`. |

The HDU 1 header records the CALSPEC library update (`PAGELM`), response release (`CSSTVER`), magnitude system (`MAG_SYS`), coverage definition (`COVDEF`), threshold (`MINCOV = 0.995`) and SED selection policy (`SEDSEL`). Coverage is the integral of `T(λ)/λ` over the covered interval divided by the same integral over the full passband. Observed SEDs were preferred; a model could be used for a missing spectrum or a failed band. Read the **band flag**, not just the star-level `sed_source`.

Flags present in this file are `ok`, `model_ok`, `partial_accepted`, `insufficient_coverage` and `no_overlap`. A finite `partial_accepted` magnitude was computed over the overlap only, without extrapolation. Decide explicitly whether to include model spectra and apply the coverage threshold for the analysis in question. Flux covariance, passband uncertainties and zero-point errors were not propagated into this FITS product.

## Example: select usable NUV photometry

Run from the repository root with NumPy and Astropy. This selects usable **NUV measurements in the parent table**, not the final comparison stars. The latter also require the magnitude, color and stellar-locus selections in the paper.

```python
import numpy as np
from astropy.table import Table

t = Table.read("data/calspec_mag_CSST20260422.fits", hdu=1)
flag = np.asarray(t["CSST_nuv_flag"]).astype(str)
mag = np.ma.filled(t["app_CSST_nuv"], np.nan)
keep = (np.isfinite(mag) & (t["CSST_nuv_coverage"] >= t.meta["MINCOV"])
        & np.isin(flag, ["ok", "model_ok"]))
print(t[keep]["file_prefix", "app_CSST_nuv", "CSST_nuv_coverage", "CSST_nuv_flag"][:5])
```

The source spectra are distributed by [STScI CALSPEC](https://www.stsci.edu/hst/instrumentation/reference-data-for-calibration-and-tools/astronomical-catalogs/calspec); the FITS file here contains their derived photometry, not the spectra.

