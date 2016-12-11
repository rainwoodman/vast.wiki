Vast's functions are very simply defined.

```vala
public unowned Array
sin (Array x, Array z);
```

Both input and output arrays are expected to be pre-allocated and the function always return the most common output argument.

This simple definition leverage a very nice runtime feature: introspection. While you can always apply the function directly, you may also load and invoke it dynamically. This is particularly useful for performing higher-order computation.

```vala
var repo = GI.Repository.get_default ();

repo.require ("Vast", "1.0");

var sin = repo.find_by_name ("Vast", "math_sin");
var x   = new Vast.Array (typeof (double), sizeof (double), {100});
var y   = new Vast.Array (typeof (double), sizeof (double), {100});

x.fill_from_value (GLib.Math.PI / 2.0);

sin.invoke ({x, z}); // compute z = sin (x)
```