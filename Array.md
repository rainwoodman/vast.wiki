The `Array` class provide an efficient multi-dimensional dense array implementation.

## Scalar-like

To create a scalar-like array, use the zero-dimension `{}` shape. This scalar held in the array can be indexed with the empty index `{}`.

```vala
var scalar = new Vast.Array (typeof (double), sizeof (double), {});

scalar.set_value ({}, 5);
```