## How to define a function: The SEPARATED_ properties

A complex is uniquely described by its vertices and cells, but for specifying functions on a complex, the description is not really useful. Consider for example the following curve:
```
$curve = new Cycle<Min>(VERTICES=>thomog([[1,0,0],[1,1,0],[0,0,1],[0,-1,-1],[0,1,-1]]),
         MAXIMAL_POLYTOPES=>[[0,1],[0,2],[0,3],[1,2],[1,4]],
         WEIGHTS=>[1,1,1,1,1]);
```
A picture of this curve looks like this:

![A tropical curve](https://bytebucket.org/hampe/atint/wiki/smoothCurveSmall.jpg)


Now if we want to define a piecewise linear function on this curve, we might want to do so by giving values on the vertices and rays. However, the two rays pointing upwards in the picture are only one ray in the corresponding fan (namely [0,0,0,1]), so if we define the values on VERTICES, we cannot give these rays different values. This is resolved by the properties SEPARATED_VERTICES, SEPARATED_MAXIMAL_POLYTOPES,SEPARATED_CODIMENSION_ONE_POLYTOPES:
* SEPARATED_VERTICES is a list of the vertices/rays of the complex, where a directional ray might appear several times for each "component" in which is appears. The precise definition of these components is given below.
```
print $curve->SEPARATED_VERTICES;
1 0 0 0
1 0 1 0
0 0 0 1
0 0 0 1
0 0 -1 -1
0 0 1 -1
```
you will see that the ray [0,0,0,1] occurs twice.
* SEPARATED_MAXIMAL_POLYTOPES and SEPARATED_CODIMENSION_ONE_POLYTOPES describe the maximal cones and codimension one faces in terms of row indices of the matrix SEPARATED_VERTICES. This allows you to determine which copy of a ray lies in which cell.

**Precise definition of SEPARATED_VERTICES:** 
Each ray r from VERTICES occurs as a row in this matrix...
	* once, if r_0 = 1 (i.e. r is a vertex)
	* k times, if r_0 = 0 (i.e. r is an unbounded ray) and k is the number of equivalence classes of maximal cones containing r with respect to the following relation:
Two maximal cones m, m' containing r are equivalent, if they are equal or there exists a sequence of maximal cones
m = m_1,...m_r = m', such that r is contained in each m_i and each intersection m_i cap m_i+1 contains at least one ray s with s_0 = 1.

The reason for this is that, when specifying a piecewise affine linear function on a polyhedral complex, the same directional ray with x0 = 0 might be assigned two different values, iff it is contained in two "non-connected" maximal cones (where connectedness is to be understood as described above).