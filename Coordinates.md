## Coordinates: which ones, how many, when...

The different types of coordinates used in polymake can be pretty confusing. This section explains, what kind of coordinates are used in a-tint and what terminology is applied to them.

### Rule 1: Everything is tropically homogenous

All cycles, functions, etc. are defined on tropical homogeneous (or projective) coordinates. I.e. they live in R^n modulo (1,..,1) (henceforth called the *tropical projective torus* of dimension n-1). So the point (1,2,3) is the same as the point (0,1,2). 

### Leading coordinates

As for polytopes, the coordinates of tropical cycles have an additional leading coordinate to distinguish between vertices and unbounded rays: Bounded vertices start with a 1, unbounded rays with a 0.
The mathematical idea behind this is that, given a polyhedral complex P in R^n, one takes a copy of it and embeds it at x_0 = 1 in R^(n+1). Then one takes the cone over it. The resulting rays have exactly the coordinates described above.

Some examples:
* The bounded line segment in the tropical projective torus of dimension 2 with vertices (0,0,0) and (0,1,0) is encoded with the property VERTICES set to `1 0 0 0` and `1 0 1 0`.
* If we turn it into the half-line going from (0,0,0) into direction (0,1,0), then they are encoded as `1 0 0 0` and `0 0 1 0`.

### Convenience functions

It can be a bit tedious to write down everything in tropical homogeneous coordinates - especially if your cycle is already defined in affine coordinates (i.e. in R^(n-1) instead of R^n). polymake provides functions that deal with this:

#### thomog

This function converts affine coordinates into tropical homogeneous coordinates. The full signature reads

`thomog(matrix, chart = 0, has_leading_coordinate=1)`

where
* matrix is a matrix of rational numbers
* chart is an Int, telling polymake, in what way R^(n-1) is identified with R^n mod (1,...,1): The coordinate indexed by chart is shifted to zero, then forgotten. thomog will insert a zero column at this position (not counting the leading coordinate). This is optional and 0 by default.
* has_leading_coordinate is a bool. It tells polymake, if the matrix has a leading 1/0 -column. This is optional and true by default.

Some examples:

```
print thomog([[1,0,0],[1,1,2],[0,-1,2]]);
1 0 0 0
1 0 1 2
0 0 -1 2
print thomog([[1,0,0],[1,1,2],[0,-1,2]],1);
1 0 0 0
1 1 0 2
0 -1 0 2
print thomog([[1,0,0],[1,1,2],[0,-1,2]],0,0);
0 1 0 0
0 1 1 2
0 0 -1 2
```

#### tdehomog

The inverse operation of thomog. Replaces homogeneous by affine coordinates by shifting a selected coordinate to 0 and forgetting it. The signature is the same:

`tdehomog(matrix, chart = 0, has_leading_coordinate=1)`

Some examples:

```
print tdehomog([[1,0,0,1],[1,1,2,3],[0,-1,2,0]]);
1 0 1
1 1 2
0 3 1
print tdehomog([[1,0,0,1],[1,1,2,3],[0,-1,2,0]],1);
1 0 1
1 -1 1
0 -3 -2
print tdehomog([[1,0,0,1],[1,1,2,3],[0,-1,2,0]],0,0);
-1 -1 0
0 1 2
-1 2 0
```