## Description [[view source](https://github.com/iannickgagnon/MDAF-objective-function/blob/main/src/objective_functions/subclasses/six_hump_camel_back.py)]

The Six Hump Camel Back function is a well-known benchmark for testing optimization algorithms due to its complex landscape with multiple local minima and two global minima. It is defined mathematically as:

$$ \LARGE f(x, y) = \left(4 - 2.1x^2 + \frac{x^4}{3}\right)x^2 + xy + \left(-4 + 4y^2\right)y^2 $$

## Visualization

Here is a link to an interactive Desmos version: https://www.desmos.com/3d/bx4eexcurg

`SixHumpCamelBack().visualize()`

<img src="https://raw.githubusercontent.com/iannickgagnon/MDAF-objective-function/main/doc/img/six_hump_camel_back_demo.png" width="1000">

`SixHumpCamelBack().visualize(plot_bounds=[(-1, 1), (-1, 1)])`

<img src="https://raw.githubusercontent.com/iannickgagnon/MDAF-objective-function/main/doc/img/six_hump_camel_back_demo_2.png" width="1000">

## Features

1. **Multimodality**: The function has six local minima, which makes it challenging for optimization algorithms to find the global minima.
2. **Global minima**: There are two global minima located at $f(x^*=<0.0898, 0.7126>)\approx-1.0316$.
3. **Search space**: Typically, the function is evaluated over the bounded region $x$ $\epsilon$ $[-3, 3]$, $y$ $\epsilon$ $[-2, 2]$.

## Discussion

The Six Hump Camel Back function is useful for evaluating the performance of optimization algorithms in terms of their ability to handle complex, multimodal landscapes. Its multiple local minima and two global minima provide a rigorous test for optimization techniques, particularly those that rely on local search heuristics. Algorithms that can effectively navigate the Six Hump Camel Back function's terrain are likely to perform well on a variety of real-world optimization problems.

## Sources

The oldest reference we could find is ([Molda & Smutnicki, 2005](https://marksmannet.com/RobertMarks/Classes/ENGR5358/Papers/functions.pdf)), but older ones may exist since the former is a review.