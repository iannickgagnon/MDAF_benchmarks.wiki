## Description [[view source](https://github.com/iannickgagnon/MDAF-objective-function/blob/main/src/objective_functions/subclasses/gramacy_and_lee.py)]

The Gramacy and Lee function is a benchmark problem for testing optimization algorithms, particularly those used for surrogate modeling and Bayesian optimization. It is defined mathematically as:

$$ \LARGE f(x) = \sin(10 \pi x) / (2x) + (x - 1)^4 $$

## Visualization

Here is a link to an interactive Desmos version we created: https://www.desmos.com/calculator/nkhgpxg2az

`GramacyLee().visualize()`

<img src="https://raw.githubusercontent.com/iannickgagnon/MDAF-objective-function/main/doc/img/gramacy_and_lee_demo.png" width="1000">

## Features

1. **Multimodality**: The function has multiple local minima, making it useful for testing optimization algorithms' ability to avoid local traps and find the global minimum.
2. **Global minimum**: The global minimum occurs at $x \approx 0.548563444$, where $f(x) \approx -0.8690111349895003$.
3. **Search space**: The function is typically evaluated over the interval $0.5 \leq x \leq 2.5$, which is the default value.
4. **Smoothness**: The function is smooth and differentiable, making it suitable for gradient-based optimization methods.
5. **Symmetry**: The function is asymmetric, with a steeper descent on one side of the global minimum and a gentler slope on the other.

## Discussion

The Gramacy and Lee function is particularly useful for evaluating surrogate models and Bayesian optimization techniques due to its non-convex nature and multiple local minima. It presents a moderate challenge for optimization algorithms, making it a valuable benchmark for assessing their performance in exploring and exploiting the search space. The function's smoothness and differentiability are advantageous for methods that utilize gradient information.

## Sources

This function was introduced by Gramacy and Lee in their paper titled _Cases for the nugget in modeling computer experiments_, published in 2012. The paper is available at: https://doi.org/10.1007/s11222-010-9224-x.
