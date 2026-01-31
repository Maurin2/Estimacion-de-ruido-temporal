# Temporal Noise Estimation – Experimental Validation

This repository contains a Jupyter Notebook used to **experimentally validate a temporal noise estimation approach** based on repeated measurements and statistical averaging.

## Overview

The notebook simulates the acquisition of a sinusoidal signal affected by additive Gaussian noise. Multiple independent measurements of the same signal are generated, averaged, and analyzed to:

- Separate the deterministic signal component from noise
- Estimate temporal noise as the statistical dispersion of measurements around their mean
- Study the effect of averaging on noise reduction
- Quantify the convergence and relative error of the noise estimator as the number of measurements increases

This analysis supports the uncertainty model used in a broader FFT-based measurement framework.

## Methodology

For a fixed sinusoidal signal:
1. Generate `M` noisy realizations (repeated measurements)
2. Compute the temporal mean signal
3. Estimate noise from the residuals with respect to the mean
4. Repeat the full experiment `R` times to evaluate estimator stability
5. Analyze convergence and relative error as a function of `M`


## Requirements

- Python 3
- NumPy
- Matplotlib

## Notes

This notebook is intended as a **demonstration and validation tool**, not as a production-ready noise estimator.

---