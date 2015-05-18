## Arithmetics with morphisms and functions

The following operations are possible:

* One can compute linear combinations of both rational functions and morphisms. Operators + and * have been overloaded accordingly:
```
$f = new Morphism<Max>(...);
$g = new Morphism<Max>(...);
$h = 3*$f - 2*$g;
```
**Note:** Both operations here are the usual ones, not the tropical version.
In case of rational functions both given by NUMERATOR and DENOMINATOR, the sum will have the product of the quotients as new representation.
* For two morphisms with matching target and domain dimensions, the composition can be computed using **morphism_composition** or one of the methods **before** and **after** of a morphism. Note that the composition does not actually require the domain of the second morphism to be contained in the image of the first. The composition will simply be defined on the preimage of the domain.
* Any morphism or rational function can be restricted to a cycle with matching dimension and which is contained in its DOMAIN using the method (or function) **restrict**.
* For a morphism f and a rational function r with matching dimension, one can compute the pullback f * r in two ways:
```
$f = new Morphism<Min>(...);
$r = new RationalFunction<Min>(...);
$s = pullback($f,$r); #First method
$s = $f * $r; #Second method
```
Again, as for morphism_composition (of which this is essentially a special case), the domain of the function need not be contained in the image of the morphism. The result will be defined on the preimage of the domain of the function.