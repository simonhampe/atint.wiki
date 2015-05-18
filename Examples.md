## Examples

The purpose of this section is to provide some basic examples of (possibly) common operations. 

### Computing the divisor of a tropical polynomial in R^n

A tropical polynomial is created like this:

```
$f = toTropicalPolynomial("max(0,x,y,z)");
```

See [this tutorial](http://polymake.org/doku.php/tutorial/polynomials_tutorial) for more on polynomials in general and [[Rational functions]] for more on rational functions.

Its divisor is computed as

```
$div = divisor( (projective_torus<Max>(3)) , rational_fct_from_affine_numerator($f));
```
Here, **projective_torus** creates the three-dimensional tropical projective torus (aka R^3) as a tropical fan with weight 1. See [[Divisors|Divisor]] for more info on how to compute divisors and [[Creation functions for commonly used tropical varieties | Creation_common]] on some convenience functions for creating common tropical varieties.

You can visualize this (without the weight labels) using the command

```
$div->BB_VISUAL(WeightLabels=>"hidden");
```

See [[Visualization]] for more details on visualization. If this is your first time running polymake, you might want to type
```
prefer("jreality");
```
before the visualization command to make polymake use jReality for drawing the divisor.

### Visualizing a curve in a tropical surface

Let's create the standard tropical hyperplane in 3-space:
```
$l = uniform_linear_space<Min>(3,2);
```

Furthermore, we compute a curve as the divisor of a rational function on $l:
```
$div = divisor($l,rational_fct_from_affine_numerator(toTropicalPolynomial("min(3x+4,x-y-z,y+z+3)")));
```

We now want to visualize these together and since we want to put the resulting picture in a slide show, we want the picture to look a bit nicer, e.g. we want to intersect both the surface and the curve with the same bounding box (we don't want the curve to continue "beyond the surface").
```
print $l->bounding_box(1);
-1 -1 -1
1 1 1
print $div->bounding_box(1);
-2 -2 -2
4 1 1
```
The command boundingBox tells us, what a "good" bounding box for a given polyhedral complex should be (again, see [[manual_visual|Visualization]] for more info). Obviously the bounding box for the curve is larger, so we want to take this one. **compose** is used to visualize several objects at the same time:
```
compose(
     $l->BB_VISUAL(WeightLabels=>"hidden",VertexStyle=>"hidden",BoundingMode=>"absolute",BoundingBox=>$div->bounding_box(1)),
     $div->BB_VISUAL(WeightLabels=>"hidden",VertexStyle=>"hidden",EdgeColor=>"red", BoundingMode=>"absolute",BoundingBox=>$div->bounding_box(1)));
```
Alternatively, we could simply specify an explicit bounding box to make the surface look more symmetric:
```
$m = new Matrix<Rational>([[-5,-5,-5],[5,5,5]]);
compose(
     $l->BB_VISUAL(WeightLabels=>"hidden",VertexStyle=>"hidden",BoundingMode=>"absolute",BoundingBox=>$m),
     $div->BB_VISUAL(WeightLabels=>"hidden",VertexStyle=>"hidden",EdgeColor=>"red",BoundingMode=>"absolute",BoundingBox=>$m));

```