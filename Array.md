The `Array` class provide an efficient multi-dimensional dense array implementation.

## Zeroed

To initialize an array with zeroes, you can either pass a pre-initialized `GLib.Bytes` object or use the `Array.zeroed` constructor.

```vala
var zeroed = new Vast.Array.zeroed (typeof (int), sizeof (int), {10});
```

## Scalar-like

To create a scalar-like array, use the zero-dimension `{}` shape. This scalar held in the array can be indexed with the empty index `{}`.

```vala
var scalar = new Vast.Array (typeof (double), sizeof (double), {});

scalar.set_value ({}, 5);
```