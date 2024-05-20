## Description

The Bukin function No. 6 is a well-known benchmark function for testing optimization algorithms. It is mathematically defined as:

$$ f(x, y) = 100 \sqrt{|y - 0.01x^2|} + 0.01 |x + 10| $$

The function is defined in a two-dimensional space, and is typically evaluated over $[-15, -5]$ for $x$ and $[-3, 3]$ for $y$.

## Visualization : `Bukin6().visualize()`

Here is a link to a Desmos version we created: [Desmos Bukin No. 6](https://www.desmos.com/3d/zccrgkwmpi)

![Bukin No. 6](https://github.com/iannickgagnon/MDAF-objective-function/blob/main/doc/img/bukin6_demo.png)

## Features

1. **Non-convexity**: The function has a non-convex shape, making it more challenging for optimization algorithms to find the global minimum.
2. **Global minimum**: The global minimum is located at \( (x^{*}, y^{*}) = (-10, 1) \) where \( f(x^{*}, y^{*}) = 0 \).
3. **Search space**: The function is evaluated over the range \( x \in [-15, -5] \) and \( y \in [-3, 3] \).
4. **Discontinuous derivative**: The function has a discontinuous derivative, which poses a challenge for gradient-based optimization methods.

## Discussion

The Bukin function No. 6 is particularly useful for testing the robustness of optimization algorithms, especially those that rely on smooth gradients. Its non-convex nature and the presence of a discontinuous derivative make it a difficult problem for many optimizers. This function is used to evaluate how well algorithms can handle complex landscapes with multiple local minima and sharp changes in gradient.

## Sources

The Bukin function No. 6 is widely used in optimization research and literature. More information can be found in optimization textbooks and research papers.
