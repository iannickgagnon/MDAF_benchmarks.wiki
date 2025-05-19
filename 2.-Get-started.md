# Importing objective functions

The `MDAF_objective_functions` library provides a variety of well-known objective functions that you can import as follows:

```python3
from MDAF_objective_functions import Ackley, Rastrigin, StyblinskiTang, DropWave
```

To see a list of all available objective functions:

```cmd
>>> import MDAF_objective_functions as of
>>> of.show_all()
Ackley
Buckin6
DropWave
...
```

# Visualizing objective functions

Each `ObjectiveFunction` class provides a `.visualize()` method for quick 2D/3D visualizations:

```cmd
>>> from MDAF_objective_functions import Bukin6
>>> Bukin6().visualize()
```

The previous commands will generate the following interactive graph:

<img src="https://github.com/iannickgagnon/MDAF-objective-function/blob/main/doc/img/bukin6_demo.png?raw=true" alt="Bukin No. 6" width="850"/>

**Note:** The star (⭐) symbol represents the global minimum.
