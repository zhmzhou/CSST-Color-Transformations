# Stellar color transformations for CSST, Gaia and Pan-STARRS1

The Chinese Space Station Survey Telescope (CSST) is a 2 m space observatory designed for wide-field imaging and slitless spectroscopy. Its planned wide survey will use the Main Survey Camera (MSC) to image about 17,500 square degrees of sky from the near-ultraviolet to the near-infrared (255–1,000 nm). In the [CSST20260422 configuration](passband/CSST20260422/README.md), the camera combines six broad bands with a narrow blue *v* band and two wider bands, WV and WI, which overlap the Gaia BP and RP passbands, respectively.

Use these relations to predict **stellar** AB magnitudes in the nine CSST20260422 imaging bands (NUV, u, v, g, r, i, z, WV and WI) from Gaia DR3 or Pan-STARRS1 (PS1) photometry. The coefficients were fitted to synthetic photometry of Milky Way stars. The archive also includes selected inverse relations, the adopted passbands, synthetic photometry of CALSPEC standards, and summary statistics for three tests in the paper. The fits describe stars in the sampled color and stellar-parameter ranges; they are not galaxy transformations.

## Where to start

| If you want to… | Use |
|---|---|
| Predict any of the nine CSST magnitudes from one color | [Single-color JSON](coefficients/csst_1color_coeff_av_corrected.json) and [worked example](coefficients/README.md) |
| Transform in the other direction (CSST to Gaia or PS1) | [Table 1](Table1_in_paper.txt); use the row for that direction, not the inverse of the forward polynomial |
| Predict NUV, u or v from more than one color | [Multicolor coefficients and usage](coefficients/README.md): Gaia or PS1 with two colors; PS1 also with three or four. All are cubic. For scatter reductions from the common-sample refits, use the Fig. 12 table below. |
| Convolve a stellar spectrum with an adopted passband | [Response curves, units and pivot wavelengths](passband/README.md) and [CSST grid](passband/CSST20260422/README.md) |
| Inspect the external spectrophotometric check | [CALSPEC catalog and quality flags](data/README.md); the FITS file contains synthetic magnitudes, not transformation residuals |

## Magnitude conventions

The single-color relation predicts a **dereddened** target magnitude: `m_target,0 = m_ref,0 + a0 + a1*C + a2*C² + a3*C³`, where the reference color `C` is also dereddened. Convert catalog Gaia Vega magnitudes to the adopted AB scale before computing colors; native PS1 AB magnitudes need no such conversion. For apparent magnitudes, subtract the appropriate extinction in each input band before the transformation and add the **target-band** extinction afterward. Do not apply either correction twice. The [coefficient guide](coefficients/README.md) gives the signs, offsets and band mappings.

## Tables accompanying the paper

| File | Rows | Contents |
|---|---:|---|
| [Table1_in_paper.txt](Table1_in_paper.txt) | 26 | 18 forward and eight independently fitted inverse single-color relations. Columns give direction, target minus reference, reference color, coefficients in ascending power and residual standard deviation (mag). |
| [Sec3_2_degree_test.txt](Sec3_2_degree_test.txt) | 9 | Gaia-to-CSST single-color fits of degrees one through four, one row per CSST band. For degree N, `std_dN_mmag` is the residual standard deviation; `max_bin_dN_mmag` is the largest absolute median residual across reference-color bins. Both are in mmag. |
| [Fig10_deltaAv_common_stats.ascii](Fig10_deltaAv_common_stats.ascii) | 54 | Two surveys × nine bands × three offsets in adopted extinction (−0.05, 0, +0.05 mag). `r` is the synthetic minus predicted magnitude, both evaluated at the same adopted extinction; `D = r(shifted) − r(baseline)` is formed **per star** before computing statistics. `median_r_mmag` and `std_r_mmag` describe the residual itself, not its change. |
| [Fig11_deltaErr_baseline_stats.ascii](Fig11_deltaErr_baseline_stats.ascii) | 18 | Changes in residual after adding photometric noise to the input bands at fixed extinction (16 draws per star). `n_stars` counts baseline stars; `n_pairs` counts retained star–draw pairs. Residual statistics are in mmag. |
| [Fig12_multicolor_checking.ascii](Fig12_multicolor_checking.ascii) | 15 | Independent cubic refits to the same 2,348,618 mock stars: one vs. two colors for Gaia; one, two and three for PS1. `median_mmag` and `sigma_mmag` describe the fitting-sample residuals. The percentages give the reduction in scatter relative to one color and to the preceding model, respectively. Four-color fits were not part of this test. |

For Figs. 10–11, the box spans the 25th to 75th percentiles of **signed** `D`, the center is its median and the whiskers are the 5th and 95th percentiles. In Fig. 11, `p95_abs_D` is instead the 95th percentile of the **absolute** change. `all_p05_D` and `all_p95_D` include draws outside the retained color intervals; `max_halfdiff_whisker` compares whiskers between two halves of the draws. `baseline_resid_std` is the unperturbed residual scatter.

The tables are whitespace-delimited text. Table 1 has introductory `#` comments. The degree-test and Fig. 12 tables have a dashed separator below the header; both can be read with Astropy, e.g. `Table.read("Sec3_2_degree_test.txt", format="ascii.fixed_width_two_line")`.

**Keywords:** CSST, Gaia DR3, Pan-STARRS1, stellar photometry, color transformations, extinction, CALSPEC.
