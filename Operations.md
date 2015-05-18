## Operations on tropical varieties

### Computing the cartesian product

The function **cartesian_product(...)** computes the cartesian product of an arbitrary, comma-separated list of tropical cycles using the same tropical addition, e.g. the product of two uniform linear spaces could be computed via
```
$p = cartesian_product( (uniform_linear_space<Max>(3,2)), (uniform_linear_space<Max>(3,1)) );
```

**Note:** Since all computations are taking place in tropical projective coordinates, it is not actually a priori clear, what coordinates the product should use. One could try to compute something like a Segre embedding, but this make the result have very large ambient dimension and is not good for computations. Here is what actually happens:
* Both cycles are converted to affine coordinates by shifting the first coordinate to 0 and forgetting it.
* The cartesian product is computed in the usual way.
* The result is converted back to homogeneous coordinates by inserting a 0-column as first coordinate.

### Computing the skeleton

This is actually an operation on polyhedral complexes, since taking the skeleton forgets the weights. The function **skeleton_complex(cycle,k,preservesRays)** computes the k-dimensional skeleton of fan. The last argument is optional, by default false and should be set to true, if you are certain that all your rays remain in the skeleton (directional rays may disappear when taking the skeleton of a polyhedral complex). In this case, ray indices will be preserved. 

### Comparing complexes

You can check if two polyhedral complexes are exactly the same, i.e. have the same rays, cones and weights up to reordering and equivalence of tropical coordinates, by calling the function **check_cycle_equality**. Note that this function will not recognize if two complex are equal up to subdivision. The function has an optional parameter //checkWeights//, TRUE by default, that determines whether weights ought to be checked for equality as well. This will be ignored if any of the complexes does not have any weights.

### Refining 

You can refine a weighted complex along any other complex containing it (as a set), using the function **intersect_container(X,Y)** 