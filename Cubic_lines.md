## Counting lines in a cubic surface

Given either 
* a nonhomogeneous tropical polynomial f of degree 3 in three variables or
* a homogeneous tropical polynomial of degree 3 in four variables, 

a-tint can look for lines (and families thereof) in the corresponding surface. For this you use the function **lines_in_cubic(f)**.

```
$h = toTropicalPolynomial("max(0, 1z-2, 2z-8, 3z-18, 1y-2, 1y+1z-6, 1y+2z-14, 2y-8, 2y+1z-14, 3y-18,1x-2, 1x+1z-6, 1x+2z-14,1x+1y-5,1x+1y+1z-11, 1x+2y-12, 2x-8, 2x+1z-14,2x+1y-12, 3x-18)"); 
$lh = lines_in_cubic($h);
```

The result is an object of type LinesInCubic. It contains lists of lines and families, all starting with LIST_... as properties. All these lists can be retrieved as a perl array via the user method **array_...**. In addition, you can retrieve all isolated solutions and all families via **all_isolated** and **all_families**. These array contain the solutions as WeightedComplex objects lying in the surface.

We can ask for the number of solutions via:
```
print $lh->N_ISOLATED;
18
print $lh->N_FAMILIES;
25
```

**Note: ** The computation of families should still be considered an experimental feature. In particular there might still be redundancies in the sense that one family is actually contained in another or an isolated solution is part of a family. a-tint attempts to reduce some of those redundancies but so far usually does not find all of them.

### Visualization

There is a method to visualize objects in a surface in 3-space called **visualize_in_surface(X,...)**. It takes a surface X and an arbitrary list of (possibly non-pure) objects. These will then be visualized in a common bounding box using random colors for the additional objects.

As an example, let's visualize all the isolated lines in the cubic above:
```
$H = divisor( (projective_torus<Max>(3)) ,rational_fct_from_affine_numerator($h));
visualize_in_surface($H,$lh->all_isolated);
```