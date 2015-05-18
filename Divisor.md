## Computing divisors of rational functions

There are two main functions to compute divisors of rational functions:

### Divisor of an arbitrary rational function
The function **divisor(X,f)** computes the divisor of the RationalFunction f on the variety X. You can compute the k-fold divisor of f by applying the ^-operator:
```
$X = new Cycle<Max>(...);
$f = new RationalFunction<Max>(...);
$g = new RationalFunction<Max>(...);
$div = divisor($X,(2*$f + 3*$g)^2); #Applies 2f+3g twice to X.
```

### Divisor of a function on your variety 
Assume you want to compute a divisor of a rational function f on a variety X, where your function is defined directly on X (via VERTEX_VALUES and LINEALITY_VALUES). Note that this only works if X is actually the DOMAIN of f.
Then you can save computation time by calling the function **divisor_nr** instead. ('nr' standing for 'no refinement', this tells a-tint that it doesn't need to refine the variety to make it compatible with the function). Apart from that, the function works exactly as divisor. 

### Chains of functions

Both functions described above actually take arbitrary lists of rational functions. They will be applied to the variety in the order they are given. The power operator can be applied to any function in the list.
An example:
```
$X = new Cycle<Min>(...);
$f = new RationalFunction<Min>(...);
$g = new RationalFunction<Min>(...);
$div = divisor($X,$f^2,$g); # Computes g * f * f * X
```

### Divisors on non-balanced complexes

a-tint can compute "divisors" of rational functions on weighted complexes that are not globally balanced. This will be done simply by discarding any codimension one cell at which the complex is not balanced and computing weights for the others as usual.