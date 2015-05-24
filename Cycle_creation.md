## Creating a tropical cycle from scratch

This section describes how to describe a tropical cycle purely in terms of vertices and maximal cells and weights:

A tropical cycle has 4-5 properties that you need to provide for a full definition. They are
* It's tropical addition: Every object lives either in the Max- or in the Min-world and they don't mix well, except when explicitly desired. This information is provided via a template parameter.
* PROJECTIVE_VERTICES: A list of both bounded vertices and unbounded rays of the polyhedral complex you want to define. See [[Coordinates]] for more on the format of these. Everything should be in tropical homogeneous coordinates and have a leading 1 or 0, depending on whether it describes a vertex or a ray. 
**Note:** You can also use VERTICES, but for technical reasons, polymake will assume that the representatives of all vertices are chosen such that the coordinate after the leading (1/0) is 0. If your input is not in that form, you have to use PROJECTIVE_VERTICES.
* MAXIMAL_POLYTOPES: These describe the maximal polyhedra of the complex in terms of the vertices. I.e. it is a list of sets of indices of VERTICES (where we start counting from 0).
* LINEALITY_SPACE: The lineality space of the complex, given by a basis. Again, this should be tropically homogeneous and every generator should have an additional leading 0.
* WEIGHTS: A vector of Integer. For the i-th entry in MAXIMAL_POLYTOPES, the i-th entry of this gives the corresponding weight.

Examples:

* The standard min-tropical line
```
$c = new Cycle<Min>(PROJECTIVE_VERTICES=>[[1,0,0,0],[0,1,0,0],[0,0,1,0],[0,0,0,1]],MAXIMAL_POLYTOPES=>[[0,1],[0,2],[0,3]],WEIGHTS=>[1,1,1]);
```
* The same line, but living in the max-world (the difference becomes clear when asking for the DEGREE of this!)
```
$c = new Cycle<Max>(PROJECTIVE_VERTICES=>[[1,0,0,0],[0,1,0,0],[0,0,1,0],[0,0,0,1]],MAXIMAL_POLYTOPES=>[[0,1],[0,2],[0,3]],WEIGHTS=>[1,1,1]);
print $c->DEGREE;
2
```
* In 3-space, a tropical surface with lineality space.
```
$c = new Cycle<Min>(PROJECTIVE_VERTICES=>[[1,0,0,0,0],[0,1,0,0,0],[0,0,1,0,0],[0,0,0,1,1,]],MAXIMAL_POLYTOPES=>[[0,1],[0,2],[0,3]],LINEALITY_SPACE=>[[0,0,0,0,1]],WEIGHTS=>[1,1,1]);
```
* If this getting too much coordinate-typing for you, you can also specify everthing in affine coordinates using thomog (see [[Coordinates]]). This is the same surface as in the last example:
```
$c = new Cycle<Min>(PROJECTIVE_VERTICES=>thomog([[1,0,0,0],[0,1,0,0],[0,0,1,0],[0,-1,-1,0]]),MAXIMAL_POLYTOPES=>[[0,1],[0,2],[0,3]],LINEALITY_SPACE=>thomog([[0,0,0,1]]),WEIGHTS=>[1,1,1]);
```