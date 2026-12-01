# Monte Carlo Pricing of an Arithmetic Asian Put

**Joshua Campbell**

Stochastic Models term project

[Read the full paper (PDF)](docs/arithmetic-asian-put-paper.pdf) · [LaTeX source](docs/arithmetic-asian-put-paper.tex) · [BibTeX bibliography](docs/references.bib)

## Abstract

This study prices a discretely monitored arithmetic Asian put under the Black–Scholes model and compares its price and Monte Carlo standard error with those of a European put. It examines time discretization with paired Euler simulations, checks simulation accuracy against the closed-form geometric Asian put price, and compares three estimators for delta, vega, and gamma. At the baseline parameters, the geometric Asian put control variate reduced the estimated pricing variance by a factor of 1,061.47 and lowered the standard error from 0.1077 to 0.0033 dollars.

## Conclusion

Across most parameter settings, the arithmetic Asian put had a lower estimated price and a smaller Monte Carlo standard error than the European put. The price estimates were closest at short maturities, at low volatility, and with few observation dates. The price gap widened as maturity, volatility, or the number of observation dates increased. The sensitivity of the option to the strike price and initial asset price was greatest when both held a similar value. In the Euler experiment, finer grids required more asset price updates, but all bias estimates were within two standard errors of zero. For the geometric Asian put, the analytical price fell within the Monte Carlo confidence interval, providing a benchmark for the simulation.

For delta and vega, the finite-difference and pathwise estimators had comparable precision. The pathwise estimators are preferred as they avoid truncation bias. The likelihood-ratio estimators were unbiased but had the highest estimated variance for all three Greeks. For gamma, the undefined derivative of the indicator function at the payoff prevented the application of the pathwise method. In this case, the finite differences gave a more precise gamma estimate than the likelihood-ratio method.

Using the geometric Asian put as a control variate reduced the estimated variance of the arithmetic Asian put price by a factor of about 1,061. The variance reduction outweighed the additional computation time, including the initial run used to estimate $b^*$. When testing different levels of volatility of the underlying asset, the arithmetic Asian put price rose, while the correlation between the arithmetic and geometric payoffs fell. The lower correlation reduces the variance reduction ratio which is consistent with the relationship between the two.

## References

- Kemna, A. G. Z., and Vorst, A. C. F. (1990). *A pricing method for options based on average asset values*. Journal of Banking & Finance, 14(1), 113–129. [Publication record](https://research.vu.nl/en/publications/a-pricing-method-for-options-based-on-average-asset-values-2/)
- Haugh, M. (2017). *Estimating the Greeks*. Columbia University, IEOR E4703 lecture notes. [PDF](https://www.columbia.edu/~mh2078/MonteCarlo/MCS_Greeks.pdf)
- Haugh, M. (2017). *Simulation efficiency and an introduction to variance reduction methods*. Columbia University, IEOR E4703 lecture notes. [PDF](https://www.columbia.edu/~mh2078/MonteCarlo/MCS_Var_Red_Basic.pdf)
