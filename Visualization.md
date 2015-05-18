## How to visualize a polyhedral complex

polymake uses several external tools for visualization. In my opinion the best one for our purposes is jreality. You can tell polymake to use jreality for visualizaion by calling one of the following functions:
```
prefer("jreality");
prefer_now("jreality");
```
where the latter is only temporary.

To draw a Cycle X, you can simply call

```
$X->BB_VISUAL;
```
(the BB standing for Bounding Box). This draws **an affine chart** of the complex intersected with a bounding box. This means that one coordinate of each vertex is shifted to 0 before visualizing. By default this is the first coordinate (index 0), but you can specify a different one by using the option "Chart=>".

```
$X->BB_VISUAL(Chart=>1);
```

### Specifying a bounding box.

There are three principal ways to do this, which you choose by setting the option BoundingMode. Possible values are:
* "relative": This is the default. This means that the function determines for each coordinate the minimum and maximum achieved in this coordinate over all //vertices// of the complex (i.e. points with leading coordinate 1 in homogeneous coordinates). Then it adds/substracts a certain constant to/from these maxima/minima and takes the resulting values as upper and lower bounds. This defines a bounding box. The constant added (which is more or less the "length" of the directional rays) is given via the option BoundingDistance and can be any rational (preferrably positive) number. By default it is 1.
* "cube": Similar to relative, except that the bounding box is always a cube (the maximal/minimal coordinate over all directions is chosen for that).
* "absolute": This means you give the function an explicit bounding box. This box is defined by a matrix, that is passed via the option BoundingBox. It should have two rows and as many columns as your complex has coordinates (withouth the leading). For each coordinate, the function will now take the maximum/minimum of these two vectors as bounds on the complex.

Let's do three examples:

* "relative":
```
$curve = new Cycle<Max>(RAYS=>thomog([[1,0,0],[1,1,0],[0,0,1],[0,-1,-1],[0,1,-1]]),MAXIMAL_CONES=>[[0,1],[0,2],[0,3],[1,2],[1,4]],WEIGHTS=>[1,1,1,1,1]);
$curve->BB_VISUAL(BoundingDistance=>4);
# Here the maximal/minimal coordinates over all vertices are
# Maxima: (x_max = 1, y_max = 0). Minimum: (x_min = 0, y_min = 0)
# Hence the bounding box is (-4 <= x <= 5, -4 <= y <= 4), since our BoundingDistance is 4
```
* "cube" (also using a different chart):
```
$curve->BB_VISUAL(BoundingMode=>"cube",Chart=>1);
```
* "absolute":
```
$curve->BB_VISUAL(BoundingMode=>"absolute",BoundingBox=>[[-5,-5],[1,1]]);
```
Try it out to see what it looks like :)

### More options

There are two other options:
* WeightLabels: A string, can be "hidden" or something else. By default, BB_VISUAL draws a point in the middle of each cell with a label indicating the row index of the cell in MAXIMAL_POLYTOPES and the weight of that cell. If this option has value "hidden", these points no longer appear. 
* CoordLabels: A string, can be "show" or something else. If this string is set to "show", BB_VISUAL supplies every vertex with a label indicating its rational coordinates. For large complexes, this can make computations very slow, so by default this value is not set.
