The `Tensor` class provide an efficient multi-dimensional dense array implementation.

## Zeroed

To initialize a tensor with zeroes, you can either pass a pre-initialized `GLib.Bytes` object or use the `Tensor.zeroed` constructor.

```vala
var zeroed = new Tensor.zeroed (typeof (int), sizeof (int), {10});
```

## Scalar-like

To create a scalar-like tensor, use the zero-dimension `{}` shape. This scalar held in the tensor can be indexed with the empty index `{}`.

```vala
var scalar = new Tensor (typeof (double), sizeof (double), {});

scalar.set_value ({}, 5);
```

## Builder

In order to generate views in a axis-wise fashion, Vast provide a `Tensor.Builder` that allow performing basic operations on specific axis.

```vala
var a = new Tensor (typeof (float), sizof (float), {10, 10});

var b = a.build ()
         .slice (0, 0, 4)
         .slice (1, 0, 4)
         .end ();
```