## Dimension

Number of independent axes.

 - `dimension` is `size_t` as it defines the size of `strides` and `shape`

## Axis

 - `ssize_t` from the outside world for negative indexing
 - `size_t` internally for indexing `strides` and `shape`
 - plural form is axes

## Index

 - `ssize_t[]` to allow negative indexing
 - length is implicitly given by the dimension
 - computes a `size_t` offset using strides and shape

## Offset

 - `size_t` to index the raw memory

## Strides

 - `ssize_t[]` to allow negative indexing
 - length is implicitly given by the dimension

## Shape

 - `size_t[]` as it define the length of each axes
 - length is implicitly given by the dimension

## Scalar

The scalar are the atoms of a dense array.

 - `scalar_size` is a `size_t`
 - `scalar_type` is a `GType`

Note that vector-like scalars (e.g. `string`) are treated by providing `scalar_size` as the product of the maximum number of elements and the actual element size.

## Raw memory

 - `GBytes` that wraps a `uint8[]` array