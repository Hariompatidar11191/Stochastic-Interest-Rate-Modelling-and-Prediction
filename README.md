# Stochastic Interest Rate Modelling and Prediction

This project implements, calibrates, and extends the Cox-Ingersoll-Ross (CIR) stochastic interest rate model on real yield curve data. The implementation, derivations, evaluations, and reports are fully packaged in a single executed Jupyter Notebook.

---

## Required Libraries

To run the notebook, install the following Python libraries:

```bash
pip install numpy pandas scipy matplotlib scikit-learn
```

If you wish to execute or convert the notebook programmatically via the command line, you will also need:

```bash
pip install jupyter nbconvert nbformat
```

---

## Methodology

### 1. Data Preprocessing
- Align training and testing datasets and sort chronologically by date.
- Standardize column names by stripping leading/trailing whitespaces.
- Resolve missing value blocks using sequential forward-fill (`ffill()`) and backward-fill (`bfill()`) to prevent look-ahead bias.
- Safeguard calculations against non-positive yields by capping values below zero at a small positive threshold (`1e-4`).

### 2. Base CIR Model & Mathematical Setup
- The instantaneous short rate $r_t$ is modeled via the SDE:  
  $$d r_t = \kappa(\theta - r_t) d t + \sigma \sqrt{r_t} d W_t$$
- Verify the **Feller Stability Condition**:  
  $$2 \kappa \theta \ge \sigma^2$$  
  to guarantee that interest rates remain strictly positive.
- Zero-coupon bond prices are calculated analytically using:  
  $$P(t, T) = A(\tau) e^{-B(\tau) r_t}$$  
  where continuously compounded yield is $y(t, \tau) = \frac{B(\tau) r_t - \ln A(\tau)}{\tau}$.

### 3. Model Calibration (Nelder-Mead)
- Calibrate parameters $(\kappa, \theta, \sigma)$ cross-sectionally on the training data by minimizing the sum of squared errors between market yields and theoretical model yields across all maturities.
- Ingest the 3-Month rate as the proxy for the short rate $r_t$.
- Accelerate the Nelder-Mead optimization to under **0.06 seconds** using a fully vectorized NumPy formulation.

### 4. Yield Curve Reconstruction & Evaluation
- Reconstruct the out-of-sample yield curve (6M, 9M, 1Y, and 2Y maturities) using *only* the 3-Month yield for that day as the model input.
- Compare predictions against the actual test yields using MAE, RMSE, and $R^2$ score.
- Ensure the out-of-sample $R^2$ exceeds the project validation threshold of **85.0%** (our model achieves **89.31%**).
- Plot cross-sectional and time-series actual vs. predicted curves.

### 5. Model Extension: Affine Jump-Diffusion (AJD)
- Add a compound Poisson process to represent sudden interest rate shocks:  
  $$d r_t = \kappa(\theta - r_t) d t + \sigma \sqrt{r_t} d W_t + d J_t$$
- Model jump size $Y$ as exponentially distributed: $Y \sim \text{Exp}(1/\mu_J)$.
- Price zero-coupon bonds in the AJD framework (solving characteristic Riccati equations with numerical trapezoidal integration).
- Calibrate the AJD parameters $(\kappa, \theta, \sigma, \lambda, \mu_J)$ and evaluate out-of-sample performance (yielding a robust **89.30%** $R^2$).
