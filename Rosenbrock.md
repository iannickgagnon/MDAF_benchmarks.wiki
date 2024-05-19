## Description

The Rosenbrock function is a widely used benchmark for testing optimization algorithms. It is defined mathematically as:

$$ f(\vec{x}) = \sum_{i=1}^{d-1} \left[ 100 (x_{i+1} - x_i^2)^2 + (x_i - 1)^2 \right] $$

Where \(d\) corresponds to the number of dimensions (`Rosenbrock.dimensionality`) with a default value of 2.

## Visualization : `Rosenbrock().visualize()`

Here is a link to a Desmos version I created: https://www.desmos.com/calculator/abcdefg

<img src="https://example.com/rosenbrock_demo.png" width="1000">

## Features

1. **Non-convexity**: The function has a narrow, curved valley containing the global minimum. Finding the valley is trivial, but converging to the global minimum is challenging.
2. **Global minimum**: The global minimum is located at $\( f(x^{*}=\<1,...,1\>\)=0 \)$.
3. **Search space**: Typically, it is evaluated over $\([-5, 10]\)$ for each dimension.
4. **Smoothness**: The function is smooth and differentiable, which is advantageous for gradient-based optimization methods.

## Discussion

The Rosenbrock function is often used to test the performance of optimization algorithms, especially in terms of their ability to handle non-convexity and narrow, curved valleys. It poses a significant challenge for many algorithms due to its complex structure and the difficulty of converging to the global minimum. As such, it serves as an important benchmark for comparing the effectiveness of different optimization methods.

## Sources

It was introduced by Howard H. Rosenbrock ([short biography](https://en.wikipedia.org/wiki/Howard_Harry_Rosenbrock)) in his 1960 article titled _An Automatic Method for finding the Greatest or Least Value of a Function_. We make this article available here with the publisher's permission : [Rosenbrock (1960).pdf](https://github.com/iannickgagnon/MDAF-objective-function/files/15370656/Rosenbrock.1960.pdf)

Another worthwhile reference is simply it's Wikipedia page : https://en.wikipedia.org/wiki/Rosenbrock_function
