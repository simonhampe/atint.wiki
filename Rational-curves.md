## Abstract rational n-marked curves

For the creation of the moduli spaces M_0,n of rational n-marked curves and a discussion of their coordinate space see [[Moduli spaces of rational curves and stable maps|Moduli_rational]].

### The data type RationalCurve

There is a data type in a-tint to represent rational curves, called RationalCurve. It stores a curve as the set of partitions induced by its bounded edges and their corresponding lengths. It can be created in several ways:

* By converting a point from the moduli space, which is given in matroid coordinates, via **rational_curve_from_matroid_coordinates<Addition>Vector<Rational>)** (The addition is needed, since min- and max-coordinates are different).
* By specifying a list of sets I in (1,..,n) (together with n) and corresponding positive  coefficients. This can either be done via N_LEAVES, INPUT_SETS and INPUT_COEFFS or be parsed as a string via INPUT_STRING. If your coefficients are all > 0 and the sets are non-redundant, you can also use SETS and COEFFS directly.
* By giving a metric on the leaves satisfying the four-point condition as an (n over 2)-vector and converting it via **rational_curve_from_metric(Vector<Rational>)**. In fact, the vector only needs to be //equivalent// to such a metric modulo the star metrics.

Examples:
```
$c = rational_curve_from_matroid_coordinates<Max>(new Vector<Rational>(1,-1,-1,0,-1,0,0,0));
     # gives the 5-marked curve v_{1,2,3}
$c = new RationalCurve(INPUT_SETS=>[[1,2,3],[4,5]],INPUT_COEFFS=>[1/3,2/3], N_LEAVES=>5);
     # gives the same curve. Note that this even works here, if you omit N_LEAVES. 
     # In this case the highest element occuring in INPUT_SETS is assumed to be the number of leaves.
$c = new RationalCurve(INPUT_STRING=>"3*(1,2) + (3,4)", N_LEAVES=>6);
     # gives a 6-marked curve with 2 bounded edges of length 3 and 1, respectively.
$c = rational_curve_from_metric(new Vector<Rational>(0,1,1,1,1,0));
     # gives the 4-marked curve v_{1,2}
```

There are also functions to convert matrices, whose rows are metric or moduli vectors to curves. They are called **rational_curve_list_from_matroid_coordinates<Addition>** and **rational_curve_list_from_metric** respectively and return each an array of RationalCurves. The following example prints out nice representations of all rays of M_0,5.
```
$m = m0n<Max>(5);
print join("\n",rational_curve_list_from_matroid_coordinates<Max>($m->VERTICES));
```

Finally, you can also compute the rational curve corresponding to an interior point of a cone in a moduli space (or a refinement thereof):
* **rational_curve_from_rays** takes a matrix of rays (that are supposed to lie in a moduli space) and computes an interior point of the cone they span, converting it to a RationalCurve
* **rational_curve_from_cone(X,n,i)** takes a weighted complex that is of the form M_0,n x Y for some Y, the number n of leaves and the index of a maximal cone of X. It then computes a curve in the interior of that cone (this allows you to compute curve types on spaces like M_0,n x R^r)

### Further conversions and calculations

You can retrieve the leaf metric and the moduli matroid coordinates of the curve via the method **metric_vector** and the function **matroid_coordinates_from_curve<Addition>**.

You can get a nice textual representation of a RationalCurve object $c by writing "$c" or simply by typing print $c;

The operators +,- and * (for scalar multiplication) have been overloaded for the type RationalCurve, so you can calculate normally with these objects. E.g. you could also compute the third example from above via
```
$s1 = new RationalCurve(SETS=>[[1,2]],COEFFS=>[1],N_LEAVES=>6);
$s2 = new RationalCurve(SETS=>[[3,4]],COEFFS=>[1],N_LEAVES=>6);
$c = 3*$s1 + $s2;
```
The addition and substraction operator keep the "history" of the operation in INPUT_SETS and INPUT_COEFFS. E.g. if you asked for the INPUT_SETS and INPUT_COEFFS of $c in the above example, you would get {1,2},{3,4} and 3,1 respectively. Note that these operations all assume that the result lies again in M_0,n. Otherwise, the result can be arbitrary. If you're not sure if your result will lie in M_0,n, you can do one of the following:
* Add up the metric_vectors of the curves and call **testFourPointCondition** with the resulting vector as parameter. This function returns an array, that is empty, if the vector describes an element of M_0,n and otherwise contains 4 leaf labels whose distances violate the four point condition.
```
$c1 = new RationalCurve(SETS=>[[3,4]],COEFFS=>[1],N_LEAVES=>5);
$c2 = new RationalCurve(SETS=>[[2,4]],COEFFS=>[1],N_LEAVES=>5);
$v = $c1->metric_vector() + $c2->metric_vector(); #This vector is NOT in M_0,5!
print join(",",testFourPointCondition($v));
1,2,3,4
```
* There is another function for computing an arbitrary linear combination for a list of curves, called **sum_curves**. You give it a list of RationalCurve objects and (optionally) a Vector of Rational coefficients and it computes the corresponding linear combination. Missing coefficients are replaced by 1.  The main difference to the standard operation is that at the end it checks if the result lies in M_0,n. If not, the function returns undef.
```
$c1 = new RationalCurve(SETS=>[[3,4]],COEFFS=>[1],N_LEAVES=>5);
$c2 = new RationalCurve(SETS=>[[2,4]],COEFFS=>[1],N_LEAVES=>5);
print defined(sum_curves($c1,$c2, new Vector<Rational>(2,-3)));

# Prints out nothing, if it is undef, 1 otherwise
```

### Graph and visualization

You can obtain the abstract (non-metric) graph corresponding to a rational curve under the property GRAPH. The unbounded edges are modelled as bounded edges connected to a vertex labelled with the number of the leaf. If you want to draw the graph including edge lengths, you simply call the method VISUAL of RationalCurve. The visualization accepts all options that the graph visualization accepts (so far, however, there is no autocomplete). E.g.:
```
$d = new RationalCurve(INPUT_STRING=>"2*(1,2) + (3,4) + (1,2,3,4) +7* (6,7) + (8,9,10) + (1,2,3,4,5)");
$d->VISUAL(VertexColor=>"green");
```
In the visualization, all terminal nodes are labelled with the number of the corr. leaf and all edge lengths are indicated in <>-brackets.