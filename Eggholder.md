## Description

The Eggholder function is a challenging optimization problem with a complex landscape, making it a popular benchmark for testing optimization algorithms. It is defined mathematically as:

$$ f(x, y) = -(y + 47) \sin\left(\sqrt{\left| \frac{x}{2} + (y + 47) \right|}\right) - x \sin\left(\sqrt{\left| x - (y + 47) \right|}\right) $$

## Visualization

Here is a link to an interactive Desmos version we created: [https://www.desmos.com/3d/zkjsc9pdn7)

`Eggholder().visualize()`

<img src="https://raw.githubusercontent.com/iannickgagnon/MDAF-objective-function/main/doc/img/eggholder_demo.png" width="1000">

## Features

1. **Multimodality**: The function has many local minima, making it difficult for optimization algorithms to find the global minimum.
2. **Global minimum**: The global minimum is approximately $f(x^*, y^*) = -959.6407$ at $x^* \approx 512$, $y^* \approx 404.2319$.
3. **Search space**: Typically, the function is evaluated over the bounded region $[-512, 512]$ for both $x$ and $y$.
4. **Complex landscape**: The Eggholder function's landscape is characterized by steep ridges and deep valleys, which pose significant challenges for optimization algorithms.

## Discussion

The Eggholder function is useful for evaluating the performance of optimization algorithms, especially in terms of their ability to navigate complex landscapes with numerous local minima. Its highly intricate surface structure makes it an excellent test case for algorithms designed to explore and exploit challenging search spaces. Success on the Eggholder function indicates robustness and effectiveness in handling a variety of real-world optimization problems.

## Sources

This function is commonly used in optimization literature and has been referenced in numerous studies and research papers focused on evaluating the efficiency and robustness of various optimization techniques.
