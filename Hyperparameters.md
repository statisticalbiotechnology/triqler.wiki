### Estimation

Hyperparameters are estimated by fitting curves to naive estimates of the corresponding quantities. The distributions were chosen based on empirical fits from a number of test datasets analyzed in the paper. In many cases this resulted in the choice for a so-called hyperbolic secant, which is similar to a normal distribution but with heavier tails.

### Plotting hyperparameter fits

The curve fits for these hyperparameter estimations can be plotted as follows:

```
python -m triqler.distribution.plot_hyperparameter_fits <triqler_input_file>
```