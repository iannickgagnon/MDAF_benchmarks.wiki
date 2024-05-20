## Description [[view source](https://github.com/iannickgagnon/MDAF-objective-function/blob/main/src/objective_functions/subclasses/ackley.py)]

The Ackley function is a widely used benchmark for testing optimization algorithms due to its rugged landscape with many local minima. It is defined mathematically as:

$$ f(\vec{x}) = -A \exp\left(-B \sqrt{\frac{1}{d} \sum_{i=1}^{d} x_i^2}\right) - \exp\left(\frac{1}{d} \sum_{i=1}^{d} \cos(C x_i)\right) + A + \exp(1) $$

The default values $\(A = 20\)$, $\(B = 0.2\)$, and $\(C = 2\pi\)$, with $d$ representing the dimensionality of the input vector $\vec{x}$. The default dimensionality (`Ackley.dimensionality`) is 2.

## Visualization

Here is a link to an interactive Desmos version we created : https://www.desmos.com/3d/jfqx9ev8fz

`Ackley().visualize()`

<img src="https://raw.githubusercontent.com/iannickgagnon/MDAF-objective-function/main/doc/img/ackley_demo.png" width="1000">

## Features

1. **Multimodality**: The function has a large number of local minima, making it challenging for optimization algorithms to find the global minimum.
2. **Global minimum**: The global minimum is located at $f(x^{*}=\<0,...,0\>\)=0$.
4. **Search space**: Typically, the function is evaluated over a bounded region, often $\[-32.768, 32.768\]$ for each dimension, which is also the default value.
5. **Smoothness**: Despite its complexity, the function is smooth and differentiable, which is advantageous for gradient-based optimization methods.

It is interesting to note that the values ± 32.768 don't have any special intrinsic meaning. Instead, it is an artifact of the fixed-point arithmetic that was prevalent on older computers. In such systems, each coordinate could fit in a 16-bit signed integer, allowing efficient representation and computation within this range.

## Discussion

The Ackley function is useful for evaluating the performance of optimization algorithms in terms of their ability to escape local minima and explore the search space. Its highly multimodal landscape presents a significant challenge for many optimization techniques, especially those that rely on local search heuristics. Algorithms that can effectively navigate the rugged terrain of the Ackley function are likely to perform well on a variety of real-world optimization problems.

## Sources

This function was introduced in David Ackley's PhD dissertation titled _A Connectionist Machine for Genetic Hill Climbing_ in 1987. His personal home page can be found here : https://www.cs.unm.edu/~ackley/.
