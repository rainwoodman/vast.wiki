Vast provides a Python API via [PyGObject](https://wiki.gnome.org/Projects/PyGObject).

```python
from gi.repository import Vast

a = Vast.Tensor(scalar_type=float, scalar_size=8, shape=[2, 2, 2])
```