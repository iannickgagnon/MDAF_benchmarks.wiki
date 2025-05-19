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

# Importing objective functions

Each `ObjectiveFunction` class provides a `.visualize()` method for quick 2D/3D visualizations:

```python3
from MDAF_objective_functions import StyblinskiTang

StyblinskiTang().visualize()
```
