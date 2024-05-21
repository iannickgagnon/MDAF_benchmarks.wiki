## Description

The Franke function is a synthetic test function commonly used for testing interpolation and surface fitting algorithms. It is defined mathematically as a sum of four exponentials:

$$
\LARGE
f(x, y) = \frac{3}{4} e^{-\frac{(9x - 2)^2 + (9y - 2)^2}{4}} + \frac{3}{4} e^{-\frac{(9x + 1)^2}{49} - \frac{9y + 1}{10}} + \frac{1}{2} e^{-\frac{(9x - 7)^2 + (9y - 3)^2}{4}} - \frac{1}{5} e^{-(9x - 4)^2 - (9y - 7)^2}
$$

The MDAF implementation uses an inverted version (i.e., multiplied by -1) for minimization purposes.

## Visualization

Here is a link to an interactive Desmos version we created: [https://www.desmos.com/calculator/franke-function](https://www.desmos.com/calculator/franke-function)

`Franke().visualize()`

<img src="https://raw.githubusercontent.com/iannickgagnon/MDAF-objective-function/main/doc/img/franke_demo.png" width="1000">

## Features

1. **Multimodality**: The Franke function has multiple peaks and valleys, making it useful for testing the ability of algorithms to fit complex surfaces.
2. **Global minimum**: The global minimum varies depending on the region of evaluation, but the function is typically evaluated over the range $[0, 1]$ for both $x$ and $y$.
3. **Search space**: The function is generally evaluated within the bounded region $[0, 1] \times [0, 1]$, which is the default domain.
4. **Smoothness**: The Franke function is smooth and continuous, making it suitable for testing interpolation and regression methods.

## Discussion

The Franke function is particularly useful for evaluating the performance of interpolation and surface fitting algorithms. Its combination of smooth peaks and valleys provides a challenging test case for algorithms designed to approximate complex surfaces. The function’s synthetic nature and well-defined mathematical properties make it a standard benchmark in the field of numerical analysis and computer graphics.

## Sources

The Franke function was introduced by Richard Franke in his 1979 paper titled _A Critical Comparison of Some Methods for Interpolation of Scattered Data_. It has since become a staple in the testing of surface fitting and interpolation algorithms due to its challenging yet well-understood characteristics.

Franke's work has had a significant impact on the development of numerical methods and remains widely cited in the field. His original paper can be found in the journal "Mathematics of Computation."
