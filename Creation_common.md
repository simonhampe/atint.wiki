## Creation functions for commonly used tropical cycles

### Uniform linear spaces

As a special case of tropical linear spaces, one can create the space associated to the uniform matroid (with trivial valuation) as
```
uniform_linear_space<Addition>(n,k; w=1)
```
where 
* Addition is either Min or Max
* n is the dimension of the ambient tropical projective torus.
* k is the (projective) dimension of the linear space.
* w is the (global) weight of the space. By default, this is 1.
In particular, this gives the matroid fan of the uniform matroid U_(n+1,k+1).

### True linear spaces

There are creation function for cycles that are supported on an affine linear space. In the special case, that a cycle is the whole projective torus, this can be created via
```
projective_torus<Addition>(n;w=1)
```
where n is the (projective) dimension and w is an integer weight.
If the cycle is given by a basis of the lineality space and a translation vector, one can use
```
affine_linear_space<Addition>(matrix; vector, w =1)
```
Note that both the generators of the lineality space in the matrix and the translation vector should be given in tropical homogeneous coordinates, but WITHOUT a leading coordinate. If the translation vector is not given, it is equal to 0. The weight w is equal to 1 by default.

### Halfspace subdivision

```
halfspace_subdivision<Addition>(a,g;w=1)
```

This creates the subdivision of the projective torus along the (true) hyperplane defined by the equation g*x = a, where a is a Rational and g is a Vector. Note that the sum over all entries in g must be 0 for this to be well-defined over tropical homogeneous coordinates.

### Matroid fans

A-tint uses the algorithms developped by Felipe Rincón to compute matroidal fans (see also [[http://matematicas.uniandes.edu.co/~ef.rincon/tropli/]] .). The original algorithm was developed for matrix matroids but has been adapted here to also work on general matroids. You compute a matroidal fan via
```
$m = matroid_fan<Addition>(m)
```
where Addition is Min or Max (determining the coordinates) and m is either a Matroid object or a matrix, whose column matroid is then considered.

