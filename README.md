# Heston Model: Fourier (SINC) Pricing and Monte Carlo Simulation

Pricing of European and digital options under the Heston stochastic volatility model with a Fourier/SINC method, cross-checked against Monte Carlo simulation using exact CIR variance sampling and Andersen's Quadratic-Exponential (QE) scheme.

Project for the Computational Finance course, M.Sc. in Quantitative Finance, University of Bologna.

## What it does

**Fourier pricer**
- Characteristic function of the log-price derived from the affine (complex CIR) structure of the model, in the numerically stable form that avoids branch jumps of the complex logarithm.
- SINC (Fourier-sine) series for the probabilities P(X_T < w) under both the risk-neutral and the share measure. The series is truncated adaptively once the relative term size drops below 1e-8.
- Prices six contracts: put, call, cash-or-nothing put/call (Pcn, Ccn) and asset-or-nothing put/call (Pan, Can). The pricer is vectorized over 100,000 simulated (S, ν) states, so a whole cross-section of paths is priced in one call.
- The SINC window X_c is chosen by a convergence test: the model's heavy left tail (ρ < 0, Feller condition violated) needs X_c ≈ 7 or more; the notebook uses 10.

**Monte Carlo**
- The variance is sampled exactly from its noncentral chi-squared transition. The log-price is updated conditionally on the variance path, with integrated variance approximated by the trapezoidal rule.
- Andersen's QE scheme for the variance. Its log-price step (Andersen, eq. 33) is the same update as for the exact scheme, so both share one function.
- Antithetic variates for both schemes, including mirroring the QE variance uniform.
- A full-truncation Euler benchmark showing the discretization bias that motivates the exact and QE schemes.

**Validation checks**
- Martingale property of S_t and of every option price along simulated paths: the MC mean of O(S(t_j), T − t_j) is checked against the t = 0 Fourier price at each month, with ±2σ bands.
- SINC prices against an independent Fourier inversion (Gil-Pelaez numerical integration) and against plain Monte Carlo at maturity.
- Empirical spot–variance correlation compared with ρ.

## Results

Parameters: λ = 1.0318, ν̄ = 0.0782, η = 1.0, ν₀ = 0.04, ρ = −0.6451, S₀ = K = 1.2, T = 1, r = 0. Simulation: 100,000 paths, 252 steps. The Feller condition fails (2λν̄ = 0.16 < η² = 1), so the variance regularly reaches zero.

Fourier prices at t = 0:

| Put | Call | Pcn | Pan | Ccn | Can |
|---|---|---|---|---|---|
| 0.082960 | 0.082960 | 0.392850 | 0.388460 | 0.607150 | 0.811540 |

- **Cross-check:** Gil-Pelaez integration agrees with the SINC prices to within 3e-7. All six Monte Carlo prices at maturity lie within 0.7σ of the Fourier prices.
- **Martingale check:** across all six options and all twelve monthly dates, the MC means stay within 1.3σ of the Fourier prices. E[S_t] stays within ±2σ of S₀.
- **Correlation:** empirical −0.6446 ± 0.0006 against a theoretical −0.6451.
- **Exact CIR vs QE:** put at maturity 0.08287 ± 0.00108 (exact) and 0.08243 ± 0.00107 (QE), against the Fourier price of 0.08296.
- **Antithetic variates:** mirroring only the asset shock Z cuts the standard error by about 1.25×. That is less than the √2 ≈ 1.41× from simply doubling the paths, because much of the put's randomness comes from the variance path. Mirroring the QE variance uniform as well gives 1.54×.
- **Euler bias:** E[S_T] is unbiased by construction, so the bias shows in the variance and in option prices. With 252 steps, E[ν_T] = 0.081 against an exact 0.065, and the put is 0.0948 against 0.0830. Both shrink only slowly: at 2,000 steps they are still 0.076 and 0.0906.

![Martingale property for each option](figures/martingale_options.png)

![Option prices vs time to maturity](figures/prices_vs_maturity.png)

## Running it

```bash
pip install -r requirements.txt
jupyter notebook heston.ipynb
```

A full run takes about 5 minutes and peaks at about 3.6 GB of RAM. On a smaller machine, set `N_traj = 10000` in the parameters cell: the run is much faster, with wider error bands. Seeds are fixed, so a full run reproduces the numbers above.

## References

- Heston, S. L. (1993). A closed-form solution for options with stochastic volatility with applications to bond and currency options. *Review of Financial Studies*, 6(2).
- Broadie, M., & Kaya, Ö. (2006). Exact simulation of stochastic volatility and other affine jump diffusion processes. *Operations Research*, 54(2).
- Andersen, L. (2008). Simple and efficient simulation of the Heston stochastic volatility model. *Journal of Computational Finance*, 11(3).
- Albrecher, H., Mayer, P., Schoutens, W., & Tistaert, J. (2007). The little Heston trap. *Wilmott Magazine*, January.
- Baschetti, F., Bormetti, G., Romagnoli, S., & Rossi, P. (2022). The SINC way: a fast and accurate approach to Fourier pricing. *Quantitative Finance*, 22(3).

## License

MIT
