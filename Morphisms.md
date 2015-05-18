## Morphisms

A morphism on a cycle in a-tint is a locally affine linear map respecting the Z^n-lattice. It can be defined in two ways:

### Method one: Matrix and translate

If the map is globally defined as x |-> Ax + b for some matrix A and a vector b, you can define it as
```
$m = new Morphism<Addition>(DOMAIN=>$X, MATRIX=>$A, TRANSLATE=>$b);
```
where Addition is Min or Max as usual and $X is a Cycle using the same addition. You can omit the DOMAIN, in which case it will be the projective torus of the right dimension. MATRIX or TRANSLATE can also be omitted. If MATRIX is not defined, it is set to be the unit matrix. The default for TRANSLATE is the zero vector.

**Note:** To be well-defined on homogeneous coordinates, the sum over the entries in a row must be the same for each row. See also the section on convenience functions below

### Method two: Explicitly giving values

You can define the morphism by giving values on the SEPARATED_VERTICES and the LINEALITY_SPACE of its DOMAIN. These values should be in tropical homogeneous coordinates but without leading coordinate. More precisely, if a row of SEPARATED_VERTICES is a vertex, this should describe the actual value of the morphism. If it is an unbounded ray (or a lineality space generator), it should describe the slope.

The corresponding properties of the morphism are called VERTEX_VALUES and LINEALITY_VALUES. As an example, we take the curve from the discussion [[here|Separated]] and define the morphism switching both rays on the right hand side upside down.
```
$curve = new Cycle<Min>(RAYS=>thomog([[1,0,0],[1,1,0],[0,0,1],[0,-1,-1],[0,1,-1]]),
         MAXIMAL_POLYTOPES=>[[0,1],[0,2],[0,3],[1,2],[1,4]],
         WEIGHTS=>[1,1,1,1,1]);
print $curve->SEPARATED_VERTICES;
1 0 0 0
1 0 1 0
0 0 0 1
0 0 0 1
0 0 -1 -1
0 0 1 -1
$m = new Morphism<Min>(DOMAIN=>$curve,VERTEX_VALUES=>[[0,0,0],[0,1,0],[0,0,1],[0,0,-1],[0,-1,-1],[0,1,1]]);
```

### Convenience functions

Often one has a map defined on affine coordinates via a matrix A and a translate b. Instead of painstakingly converting these to a homogeneous version, one can simply use
```
morphism_from_affine<Addition>(A,v; domain_chart = 0, target_chart = 0);
```
The two _chart - arguments define how the domain and target space are identified with the affine coordinates, i.e. which coordinate is shifted to 0. Both are 0 by default.

For Method 2, one can use [[thomog|Coordinates]] to use affine coordinates.



