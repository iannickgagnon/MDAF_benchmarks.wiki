## Description [[view source](https://github.com/iannickgagnon/MDAF-objective-function/blob/main/src/objective_functions/subclasses/gramacy_and_lee.py)]

The Gramacy and Lee function is a benchmark problem for testing optimization algorithms, particularly those used for surrogate modeling and Bayesian optimization. It is defined mathematically as:

$$ \LARGE f(x) = \sin(10 \pi x) / (2x) + (x - 1)^4 $$

## Visualization

Here is a link to an interactive Desmos version we created: https://www.desmos.com/calculator/nkhgpxg2az

`GramacyLee().visualize()`

<img src="https://raw.githubusercontent.com/iannickgagnon/MDAF-objective-function/main/doc/img/gramacy_and_lee_demo.png" width="1000">

## Features

1. **Multimodality**: The function has multiple local minima, making it useful for testing optimization algorithms' ability to avoid local traps and find the global minimum.
2. **Global minimum**: The global minimum occurs at $x^* \approx 0.548563444$, where $f(x^*) \approx -0.8690111349895003$.
3. **Search space**: The function is typically evaluated over the interval $0.5 \leq x \leq 2.5$, which is the default value.
4. **Smoothness**: The function is smooth and differentiable, making it suitable for gradient-based optimization methods.

## Discussion

The Gramacy and Lee function was introduced in (Gramacy & Lee, 2012) in the context of surrogate modeling ([click here](https://en.wikipedia.org/wiki/Surrogate_model)). Its multimodal landscape makes it an interesting optimization problem, which is why it is included here.

## Sources

This function was introduced by Gramacy and Lee in their article titled _Cases for the nugget in modeling computer experiments_, published in 2012. The article is available at: https://doi.org/10.1007/s11222-010-9224-x.
