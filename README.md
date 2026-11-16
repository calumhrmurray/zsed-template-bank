# zsed template banks (LSx v0.92 redshifts), exported 2026-11-16

These are the SED banks behind the redshifts of LSx (Legacy Surveys griz + SPHEREx 0.75-5 um spectrophotometry, galaxies at z < 0.6). Each bank holds 1,000 rest-frame SEDs drawn from a wide CIGALE prior. Each SED carries a smooth correction learnt from real spectra, and each has a prior weight.

**The fit is a sum over templates, not a combination of them.** Each SED is fitted on its own with one free amplitude, and the likelihoods are added with the prior weights:

    p(f | z) = sum_k  w_k  max_A  N( f ; A * zp * T_k(z), C )        (or the integral over ln A)
    p(z | f) ∝ p(f | z)                                                (flat prior in z)

## Which file

| file | use it when | precision on LSx* |
|---|---|---|
| `zsed_n_opt_bank.npz` | **SEDs + weights only.** This bank was trained to be used alone; start here | 0.0074 |
| `zsed_L11_bank.npz` | you can also marginalise the 8 additive rest-frame modes (below). This is the LSx v0.92 headline | 0.0070 |

\* Mean sigma_NMAD over dz = 0.05 bins at 0.05 < z < 0.6, on 5.5 M spec-z in cells never used in training. eazy with the fsps bank gave 0.0102 on the same objects. The L11 SEDs were trained with the modes switched on. They have not been tested without the modes, so use n_opt if you won't use the modes.

## Contents (both files)

| key | shape | meaning |
|---|---|---|
| `wave_um` | 1488 | rest wavelength, um; uniform in ln(lambda) (R = 500); 0.25 to 4.9 |
| `sed` | 1000 x 1488 | **the templates**: rest F_nu, arbitrary units (median over 0.5 to 3 um = 1). Each bin is the mean of F_nu over the bin, so narrow lines keep their flux |
| `weight` | 1000 | **prior weight** per template, sums to 1 |
| `zp_legacy`, `legacy_bands` | 7 | learnt zero-point factors for Legacy DR9/DR10 g, r, i, z (DECam; BASS g, r; MzLS z) |
| `sigma_legacy` | 7 | learnt fractional model error for those bands |
| `zp_spherex`, `sigma_spherex` | 102 | the same for the SPHEREx channels of our co-adds |
| `spherex_pivot_um`, `spherex_detector`, `spherex_hei_masked` | 102 | each channel's pivot wavelength (observed frame), detector (1-6), and whether it was masked (He I airglow; zp left at 1) |
| `sed_sps` | 1000 x 1488 | the templates before the learnt correction (pure CIGALE) |
| `age_main` ... `age_mass` | 1000 each | CIGALE parameters per template (ages in Myr, `log_ssfr` in yr^-1; `log_mstar_per_norm` turns the amplitude into stellar mass) |
| `modes`, `mode_sigma` | 8 x 1488, 8 | L11 only: additive rest-frame modes and their prior widths |

## How to use them, in order of importance

**1. Templates and weights.** For each z on a grid and each template k: shift T_k to the observed frame (lambda_obs = lambda_rest (1+z)) and integrate through your filters (snippet below). Fit the amplitude A > 0, and add the likelihoods across templates with `weight` (logsumexp of chi^2/2 terms plus ln w_k). **Don't** fit non-negative combinations of templates: the weights and the corrections were learnt for one template at a time.

**2. Model error. Without it the bank over-commits.** Use the covariance `C = sigma_obs^2 + (sigma_j * f_model)^2`. We learnt sigma_j per band: about 3.8 % for SPHEREx channels and 0.3-9 % for Legacy (`sigma_legacy`). For other bands, start at 3-5 %. Without this term, sigma_NMAD on bright galaxies goes from 0.003 to 0.016. In eazy terms this is the template error function, but flat in wavelength and per observed band.

**3. Zero points.** Ours are defined by `model flux = zp * (template through filter)`; the equivalent correction to the data is to multiply observed fluxes by `1/zp`. Each group of bands had its own free amplitude (Legacy separately from SPHEREx), so only ratios within a group mean anything.

- **Legacy griz:** within 2 % of 1.
- **SPHEREx:** a tilt across the band, smooth within each detector (median per detector, L11):

  | detector | D1 | D2 | D3 | D4 | D5 | D6 |
  |---|---|---|---|---|---|---|
  | observed um | 0.75-1.11 | 1.11-1.63 | 1.65-2.39 | 2.45-3.78 | 3.84-4.42 | 4.43-4.99 |
  | zp | 1.12 | 1.06 | 1.02 | 0.97 | 0.90 | 0.91 |

  These zero points were learnt **jointly** with the templates' rest-frame corrections. Over z < 0.6 an observed-frame tilt and a rest-frame tilt are only partly separable, so read the zero points as "what these templates need on these data", not as a measurement of SPHEREx's calibration. If you fit SPHEREx photometry with these templates, apply them. **For any other photometry (Euclid, HSC, ...), fit your own zero points:** one factor per band, from the median data/model ratio of the best-fit template at the spec-z over a spec-z sample, iterated two or three times (as eazy does).

**4. The modes (L11 only, optional).** `f_model = A T_k + sum_l b_l M_l`, with M_l redshifted and integrated like the templates, and b_l ~ N(0, (S mode_sigma_l)^2), where S is the object's median flux on the SED normalisation. Marginalise b analytically: replace C by C + M diag((S mode_sigma)^2) M^T, which costs one small matrix per object and z. They give a little freedom in shape, mostly at CO 2.3 um and PAH 3.3 um, and gain about 6 % in sigma_NMAD.

## The weights

- They're concentrated: 11 templates hold half the weight in L11, 55 hold 90 % and 189 hold 99 %. The effective number is 30 for L11 and 42 for n_opt. Keep all 1,000: a low-weight template still wins when it's the only one that fits, such as an AGN-dominated SED.
- They're a **type prior** for galaxies like those in DESI's bright galaxy sample (r < ~20.5, z < 0.6), learnt with the n(z) flattened. They're **not** a redshift or magnitude prior. The heaviest templates are old, passive, near-solar metallicity; AGN templates (SKIRTOR) hold 17.5 % of L11's weight.
- For populations unlike that sample, such as high-z lensed sources, uniform weights are the safer start.

## Limits

- **Rest range 0.25-4.9 um.** Above about 4.9 um no data constrain the correction; it runs away (a factor of 5 by 5.3 um), so it's cut. Below 0.3 um the correction is constrained only by griz at z of about 0.4-0.6. **Nothing below 0.25 um**, so for z > 1 sources the templates don't reach observed optical bands.
- Trained on DESI galaxies at z < 1 (weighted flat over 0 to 0.6), r < ~20.5; redshift grid to 1.5.

## Templates through a filter

```python
import numpy as np
b = np.load("zsed_n_opt_bank.npz")
lam, T, w = b["wave_um"], b["sed"].astype(float), b["weight"]
def model_fluxes(z, filters):            # filters: list of (lam_um, transmission), observed frame, photon-counting
    lo = lam * (1 + z)
    return np.stack([np.trapz(np.interp(lo, fl, ft, 0, 0) * T / lo, lo, axis=1) / np.trapz(ft / fl, fl)
                     for fl, ft in filters], 1)          # mean F_nu in each band, [1000, n_filters]
```

## How they were made

- **Templates:** CIGALE 2025.1 modules. The SFH is delayed-tau with an optional quench or rejuvenation step and a burst. Stellar populations are BC03 with a Chabrier IMF and free metallicity, plus nebular lines and continuum. Attenuation is modified starburst with free slope and 2175 A bump. Dust emission is DL14 (PAH 3.3 um included), and a quarter of the draws carry a SKIRTOR AGN. 1,000 were picked from 1 M draws of a deliberately wide prior.
- **Learnt parts:** each template is multiplied by exp(a_0 + a_k): a_0 shared, a_k per template, both smooth in ln(lambda). These were learnt by gradient descent together with the weights, zero points and model errors. The objective was ln p(z_spec | photometry) on about 570 k DESI galaxies with SPHEREx + Legacy griz. One example of what they learnt: every template is pulled down by about 20 % at 3.3 um, because CIGALE's PAH feature is too strong for these galaxies.

Built by `src/zsed/export_bank.py` in calumhrmurray/spherex-allsky (private) from banks `n_opt` (2026-11-07) and `L11_opt_modes8_learn_s0` (2026-11-08, commit 3efc20b).
