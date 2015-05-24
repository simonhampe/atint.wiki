## Rational functions

A rational function is a quotient of two homogeneous polynomials of the same degree (As in algebraic geometry, these conditions are necessary to make it a well-defined function on tropical projective coordinates). That is in fact all that is needed to define it, though one can also define an additional DOMAIN, on which the function should be defined.

### Method 1: A quotient of polynomials

One can define a rational function via:

```
$r = new RationalFunction<Addition>(DOMAIN=>$X, NUMERATOR=>$p, DENOMINATOR=>$q);
```
where Addition is Min or Max as usual, $X is a cycle whose ambient dimension matches the number of variables of the polynomials and $p,$q are Polynomial<TropicalNumber<Addition> >, homogeneous and of the same degree. DOMAIN can be omitted, in which case it is the projective torus of the right dimension.

#### Interlude: Defining polynomials

One can define tropical polynomials just like any other polynomial, see [this tutorial](http://polymake.org/doku.php/tutorial/polynomials_tutorial) for an introduction. There is, however, a special convenience function for tropical polynomials, as they are often written in a more explicit form, using min/max and +:
```
$p = toTropicalPolynomial("min(0,x,y)");
print $p;
x0 + x1 + 0
```
**Note:** a-tint does not care about the rings of the numerator and denominator, as long as the numbers of variables match.

### Method 2: Prescribing values

Just as for morphisms, one can define values and slopes on SEPARATED_VERTICES and LINEALITY_SPACE. The corresponding properties are called VERTEX_VALUES and LINEALITY_VALUES. Both are vectors of rational numbers, (i.e. no homogeneous coordinates are required).

As an example, we take again the curve from [[this discussion|Separated]] and define the function that is 0 on the bounded edge and has slope 1 on all outgoing rays.
```
$curve = new Cycle<Min>(VERTICES=>thomog([[1,0,0],[1,1,0],[0,0,1],[0,-1,-1],[0,1,-1]]),
         MAXIMAL_POLYTOPES=>[[0,1],[0,2],[0,3],[1,2],[1,4]],
         WEIGHTS=>[1,1,1,1,1]);
print $curve->SEPARATED_VERTICES;
1 0 0 0
1 0 1 0
0 0 0 1
0 0 0 1
0 0 -1 -1
0 0 1 -1
$r = new RationalFunction<Min>(DOMAIN=>$curve,VERTEX_VALUES=>[[0,0,1,1,1,1]]);
```
**Note:** While, in theory, every such function can also be written as a quotient of tropical polynomials, there is currently no function in a-tint for computing this.

### Convenience functions

If one has a (non-homogeneous) tropical polynomial p defining the function on affine coordinates, one can use e.g. **rational_fct_from_affine_numerator(p; chart=0)**, where chart again prescribes how the domain space is identified with the affine coordinates, i.e. which coordinate is shifted to 0.
```
$p = toTropicalPolynomial("min(0,a,b)");
$r = rational_fct_from_affine_numerator($p);
print $r;
(x0 + x1 + x2) / (x0)
```
There is an analogous function **rational_fct_from_affine_denominator**.

