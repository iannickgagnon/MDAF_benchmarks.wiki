## Description

The Langermann function is a multimodal test function used for benchmarking optimization algorithms. It is particularly known for its complex landscape, which features multiple local minima and a global minimum that is difficult to locate. The Langermann function is defined mathematically as:

$$ \LARGE f(\vec{x})=\sum_{i=1}^{m}c_{i}\exp\left( -\frac{1}{\pi}\sum_{j=1}^{d}\(x_{j}-A_{ij}\)^2 \right) \cos\left(-\pi\sum_{j=1}^{d}\(x_{j}-A_{ij}\)^2\right) $$

where

$$ \LARGE
\textbf{A}=\begin{bmatrix}
3 & 5 \\
5 & 2 \\
2 & 1 \\
1 & 4 \\
7 & 9 \\
\end{bmatrix}
$$

## Visualization

Here is a link to an interactive Desmos version: https://www.desmos.com/3d/ba2hgstckz


```python3
# Instantiate objective function
foo = Langermann()

# Define a common colormap
plot_kwargs = {'cmap': 'hsv'}

# Visualize the objective function
foo.visualize(plot_2d_kwargs=plot_kwargs,
              `plot_3d_kwargs=plot_kwargs)
```

<img src="https://raw.githubusercontent.com/iannickgagnon/MDAF-objective-function/main/doc/img/langermann_demo.png" width="1000">

## Features

1. **Multimodality**: The function has multiple local minima, making it challenging for optimization algorithms to locate the global minimum.
2. **Global minimum**: The global minimum is difficult to define exactly due to the nature of the parameters, but the function typically has a minimum value in the specified domain.
3. **Search space**: The function is generally evaluated within the bounded region \( 0 \leq x, y \leq 10 \).
4. **Complexity**: The landscape of the function includes multiple peaks and valleys, providing a significant challenge for optimization techniques.

## Discussion

The Langermann function is particularly useful for evaluating the performance of optimization algorithms due to its complex and multimodal landscape. The presence of numerous local minima requires algorithms to effectively explore the search space to locate the global minimum. This makes the Langermann function a valuable test case for global optimization methods, particularly those that are designed to escape local optima and explore extensively.

The oscillatory nature of the function, with its exponential and cosine components, creates a challenging environment for both gradient-based and heuristic optimization methods. Success in optimizing the Langermann function indicates robustness and efficiency in handling complex, multimodal optimization problems. The function is often used in comparative studies to benchmark the performance of different optimization algorithms, providing insights into their strengths and weaknesses.

## Sources

1. Langermann function reference in "A Review of Test Problems in Optimization" by Ali, M., & Torn, A. (2004). This paper provides a comprehensive review of various test functions used in optimization, including the Langermann function. The original paper can be accessed through various academic databases.
2. "Test Functions for Global Optimization Algorithms" by Hedar, A. R., and Fukushima, M. This resource includes detailed information on the formulation and application of the Langermann function in the context of optimization research. It is available online at [http://www-optima.amp.i.kyoto-u.ac.jp/member/student/hedar/Hedar_files/TestGO.htm](http://www-optima.amp.i.kyoto-u.ac.jp/member/student/hedar/Hedar_files/TestGO.htm).
