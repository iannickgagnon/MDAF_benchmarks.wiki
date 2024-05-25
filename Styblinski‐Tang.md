## Description

The Styblinski-Tang function is a well-known benchmark for testing optimization algorithms due to its complex landscape with multiple local minima. It is defined mathematically as:

$$ f(\vec{x}) = \frac{1}{2} \sum_{i=1}^{d} \left(x_i^4 - 16x_i^2 + 5x_i\right) $$

with \(d\) representing the dimensionality of the input vector \(\vec{x}\). The default dimensionality (`StyblinskiTang.dimensionality`) is 2.

## Visualization

Here is a link to an interactive Desmos version: https://www.desmos.com/calculator/zjtadxl5cu

`StyblinskiTang().visualize()`

<img src="https://raw.githubusercontent.com/iannickgagnon/MDAF-objective-function/main/doc/img/styblinski_tang_demo.png" width="1000">

## Features

1. **Multimodality**: The function has multiple local minima, creating a challenging optimization landscape.
2. **Global minimum**: The global minimum for the function is located at \(x^* = (-2.903534, ..., -2.903534)\), with the function value at the global minimum being approximately \(f(x^*) \approx -39.16617d\).
3. **Search space**: Typically, the function is evaluated over the bounded region \([-5, 5]\) for each dimension, which is also the default value.
4. **Symmetry**: The function is symmetric and the local minima are uniformly distributed, making it an interesting test case for symmetric optimization problems.

## Discussion

The Styblinski-Tang function is useful for evaluating the performance of optimization algorithms in terms of their ability to navigate and converge in a complex, multimodal landscape. Its multiple local minima provide a rigorous test for optimization techniques, particularly those that rely on global search capabilities. Algorithms that can effectively handle the Styblinski-Tang function's landscape are likely to perform well on a variety of real-world optimization problems.

## Sources

The Styblinski-Tang function was introduced by M. A. Styblinski and T. Tang in their 1990 paper titled "Experiments in nonconvex optimization: Stochastic approximation with function smoothing and simulated annealing," published in Neural Networks. More detailed information can be found in optimization repositories and academic resources such as the [Virtual Library of Simulation Experiments](https://www.sfu.ca/~ssurjano/stybtang.html) and [R Documentation](https://search.r-project.org/CRAN/refmans/EmiR/html/styblinski_tang_func.html).
