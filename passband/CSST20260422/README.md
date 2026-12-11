# CSST imaging throughputs — CSST20260422

These nine files tabulate the total response of the telescope optics, imaging filter and detector for the **CSST20260422** configuration. They are instrument response curves, not filter-glass transmission alone. An individual file contains two comment lines followed by 901 wavelength/throughput pairs, sampled every 10 Å from 2000 to 11000 Å (200–1100 nm). This is the common tabulation grid, not the useful wavelength range of each filter.

| Band group | Files |
|---|---|
| Near-ultraviolet and blue | [NUV](nuv_throughput.txt), [u](u_throughput.txt), [narrow v](v_throughput.txt) |
| Optical g, r, i, z | [g](g_throughput.txt), [r](r_throughput.txt), [i](i_throughput.txt), [z](z_throughput.txt) |
| Wide bands | [WV](wv_throughput.txt), [WI](wi_throughput.txt) |

The column labels are `lambda_Angst` (wavelength in Å) and `throughput` (dimensionless). Filenames use lowercase `nuv`, `wv` and `wi`; the manuscript labels are NUV, WV and WI. There is **no CSST y band in this release**. The y response one directory above belongs to PS1.

Read any file with `numpy.loadtxt`; it skips lines starting with `#`. Several curves have very small negative tabulated values (as low as −0.000009). Set these to zero for a physical photon-counting response. See the [parent guide](../README.md) for the integration convention, pivot-wavelength example and comparison with Gaia and PS1.
