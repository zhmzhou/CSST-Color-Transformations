# Stellar color transformations for CSST, Gaia and Pan-STARRS1

The Chinese Space Station Survey Telescope (CSST) is a 2 m space observatory designed for wide-field imaging and slitless spectroscopy. Its planned wide survey will use the Main Survey Camera (MSC) to image about 17,500 square degrees of sky from the near-ultraviolet to the near-infrared (255–1,000 nm). In the [CSST20260422 configuration](passband/CSST20260422/README.md), the camera combines six broad bands with a narrow blue *v* band and two wider bands, WV and WI, which overlap the Gaia BP and RP passbands, respectively.

Use these relations to predict **stellar** AB magnitudes in the nine CSST20260422 imaging bands (NUV, u, v, g, r, i, z, WV and WI) from Gaia DR3 or Pan-STARRS1 (PS1) photometry. The coefficients were fitted to synthetic photometry of Milky Way stars. The archive also includes selected inverse relations, the adopted passbands, synthetic photometry of CALSPEC standards, and summary statistics for three tests in the paper. The fits describe stars in the sampled color and stellar-parameter ranges; they are not galaxy transformations.

## Where to start

| If you want to… | Use |
|---|---|
| Predict any of the nine CSST magnitudes from one color | [Single-color JSON](coefficients/csst_1color_coeff_av_corrected.json) and [worked example](coefficients/README.md) |
| Transform in the other direction (CSST to Gaia or PS1) | [Table 1](Table1_in_paper.txt); use the row for that direction, not the inverse of the forward polynomial |
| Predict NUV, u or v from more than one color | [Multicolor coefficients and usage](coefficients/README.md): Gaia or PS1 with two colors; PS1 also with three or four. All are cubic. For the common-sample comparison, see [Fig. 11](Fig11_multicolor_checking.ascii). |
| Convolve a stellar spectrum with an adopted passband | [Response curves, units and pivot wavelengths](passband/README.md) and [CSST grid](passband/CSST20260422/README.md) |
| Inspect the external spectrophotometric check | [CALSPEC catalog and quality flags](data/README.md); the FITS file contains synthetic magnitudes, not transformation residuals |

## Magnitude conventions

The single-color relation predicts a **dereddened** target magnitude: `m_target,0 = m_ref,0 + a0 + a1*C + a2*C² + a3*C³`, where the reference color `C` is also dereddened. Convert catalog Gaia Vega magnitudes to the adopted AB scale before computing colors; native PS1 AB magnitudes need no such conversion. For apparent magnitudes, subtract the appropriate extinction in each input band before the transformation and add the **target-band** extinction afterward. Do not apply either correction twice. The [coefficient guide](coefficients/README.md) gives the signs, offsets and band mappings.

## Tables accompanying the paper

| File | Rows | Contents |
|---|---:|---|
| [Table1_in_paper.txt](Table1_in_paper.txt) | 26 | 18 forward and eight independently fitted inverse single-color relations. Columns give direction, target minus reference, reference color, fit interval, coefficients in ascending powers of color and residual standard deviation (mag). |
| [Sec3_2_degree_test.txt](Sec3_2_degree_test.txt) | 9 | Gaia-to-CSST single-color fits of degrees one through four, one row per CSST band. For degree N, `std_dN_mmag` is the residual standard deviation; `max_bin_dN_mmag` is the largest absolute median residual across reference-color bins. Both are in mmag. |
| [Fig9_deltaAv_common_stats.ascii](Fig9_deltaAv_common_stats.ascii) | 54 | Gaia and PS1 predictions for nine bands at three offsets in adopted extinction (−0.05, 0, +0.05 mag). `r` is the synthetic minus predicted magnitude, both evaluated at the same adopted extinction; `D = r(shifted) − r(baseline)` is formed **per star** before computing statistics. `median_r_mmag` and `std_r_mmag` describe the residual itself, not its change. |
| [Fig10_deltaErr_baseline_stats.ascii](Fig10_deltaErr_baseline_stats.ascii) | 18 | Changes in residual after adding photometric noise to the input bands at fixed extinction (16 draws per star). `n_stars` counts baseline stars; `n_pairs` counts retained star–draw pairs. Residual statistics are in mmag. |
| [Fig11_multicolor_checking.ascii](Fig11_multicolor_checking.ascii) | 15 | Cubic fits to NUV, u and v using one or two Gaia colors or one to three PS1 colors. All models, including the single-color baseline, were refitted and evaluated on the same 2,357,187 stars without residual clipping. `median_mmag` and `sigma_mmag` give the median and standard deviation of the residuals. The two percentages compare scatter with the one-color model and the preceding model, respectively. |

Figures 9 and 10 use the same 1,936,219 stars. The boxes show the 25th–75th percentiles of the **signed** residual change `D`, with the median inside and whiskers at the 5th and 95th percentiles. In Fig. 10, `p95_abs_D` is the 95th percentile of the **absolute** change, not the upper whisker. `all_p05_D` and `all_p95_D` include draws outside the retained color intervals; `max_halfdiff_whisker` compares whiskers between two halves of the draws. `baseline_resid_std` is the unperturbed residual scatter.

The tables are whitespace-delimited. Table 1 and the Fig. 11 table begin with `#` comments. Read the Fig. 11 table with `Table.read("Fig11_multicolor_checking.ascii", format="ascii.basic")` and the degree-test table with `Table.read("Sec3_2_degree_test.txt", format="ascii.fixed_width_two_line")` after importing `Table` from `astropy.table`.

**Keywords:** CSST, Gaia DR3, Pan-STARRS1, stellar photometry, color transformations, extinction, CALSPEC.
