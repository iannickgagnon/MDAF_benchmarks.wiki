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
2. **Global minima**: There are two global minima located at \((x, y) \approx (\pm 0.0898, \mp 0.7126)\), with a function value of approximately \(-1.0316\).
3. **Search space**: Typically, the function is evaluated over the bounded region \([-3, 3]\) for \(x\) and \([-2, 2]\) for \(y\).
4. **Complexity**: The combination of polynomial terms and the mixed \(xy\) term contributes to the function's complexity and multiple local minima.

## Discussion

The Six Hump Camel Back function is useful for evaluating the performance of optimization algorithms in terms of their ability to handle complex, multimodal landscapes. Its multiple local minima and two global minima provide a rigorous test for optimization techniques, particularly those that rely on local search heuristics. Algorithms that can effectively navigate the Six Hump Camel Back function's terrain are likely to perform well on a variety of real-world optimization problems.

## Sources

The Six Hump Camel Back function was introduced by D. J. Beale in 1970. It has since been widely used as a standard benchmark in the field of optimization. More information about this function can be found on various academic and optimization resources, such as the [Virtual Library of Simulation Experiments](https://www.sfu.ca/~ssurjano/camel6.html) and [Alroomi's Benchmark Functions](http://www.al-roomi.org/benchmarks/unconstrained/2-dimensions/56-six-hump-camel-back-function)&#8203;:citation[【oaicite:1】]&#8203;&#8203;:citation[【oaicite:0】]&#8203;.
