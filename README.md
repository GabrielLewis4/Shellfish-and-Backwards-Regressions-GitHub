This project explains a Bayesian statistical method for inverting a seasonal time-series regression model: inferring the unknown seasons at which several time-series were generated.

This method is useful in scientific settings where measurements may pin down time-spacings between past outcomes, but their absolute time or season must be inferred. More generally, this method allows one to recover the missing values of regressors given only outcomes and a reasonably precisely-estimated regression model.

It is the core analytic tool behind the following publication:

Brown, J., and G. Lewis (2023). “Inferring Shell-Fishing Seasonality from the Isotopic Composition of Biogenic Carbonate: A Bayesian Approach.” CAA2023 Conference Proceedings. https://doi.org/10.5281/zenodo.8401325

The main file, `Shellfish_and_Backwards_RegressionsV4.Rmd' requires the R packages declared in the first code chunk, but is otherwise self-contained. When executed (easiest in Rstudio) it runs simulations and produces an .html document, a report that can be read easily in any browser.
