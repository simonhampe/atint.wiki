## Local computations

a-tint has a mechanism to allow computations locally around a given set of cones:
Each Cycle has a property LOCAL_RESTRICTION. This is an IncidenceMatrix (or list of sets of ray indices). Each of these sets of ray indices is supposed to describe a cone of the complex - though not necessarily a maximal one. 

If you define a complex with this property, then all computations will only be done "around" these cones. E.g. a-tint will only recognize those codimension one faces that contain one of the cones described in LOCAL_RESTRICTION.

**Note:** It is important, that all maximal cones of a restricted complex contain one of the LOCAL_RESTRICTION cones.

This way a bounded complex can also be made "balanced": 
```
$w = new Cycle<Max>(VERTICES=>thomog([[1,0],[1,-1],[1,1]]),MAXIMAL_POLYTOPES=>[[0,1],
      [0,2]],WEIGHTS=>[1,1],LOCAL_RESTRICTION=>[[0]]);
print $w->IS_BALANCED;
1
```
The above example describes the bounded line segment [-1,1] in R, subdivided at 0. Since we restrict ourselves locally to the vertex 0, the outer codimension one faces are not detected by a-tint and the complex is balanced.

This can improve computation speed, e.g. when one is only interested in the weight of a divisor at a certain cone.

There are some convenience functions to create a local variety from a global one:
* **local_restrict(X,C)**: Takes a variety and localizes at a set of cones C. It removes all maximal cones that do not contain one of these cones. Here, C is an IncidenceMatrix, i.e. it is of the same form as e.g. MAXIMAL_POLYTOPES.
* **local_ray(X,r)**: Takes a variety and localizes at a ray/vertex, given by its row index r in VERTICES.
* **local_codim_1(X,c)**: Takes a variety and localizes at a codimension one face, given by its row index in CODIMENSION_ONE_POLYTOPES.
* **local_point(X,v)**: Takes a variety and refines it such that a given point v (in homog. coordinates, with leading coordinate) is in the polyhedral structure. Then it localizes at this point. This returns an error message if v is not actually in the complex.

Some examples:

```
$X = uniform_linear_space<Max>(3,2);
$X1 = local_restrict($X,new IncidenceMatrix([[0],[2,3])); 
     #The tropical hyperplane, locally around the 0-th ray and the maximal cone spanned by rays 2 and 3.
     #As a set this can be interpreted as the union of an open neighborhood of ray 0 and the interior of the maximal       
     #cone <2,3>
$X2 = local_ray($X,0); #An open neighborhood of ray 0.
$X3 = local_codim_1($X,0); #An open neighborhood of the codimension one face no. 0 (which is a ray)
$X4 = local_point($X, new Vector<Rational>([1,0,1,1,0]));
     #Refines the surface such that it contains the point (0,1,1,0), then takes an open neighborhood of that
```
For details see the internal documentation of these functions.

## Delocalizing ##

If you have a locally restricted complex and you would like to obtain the same complex without the LOCAL_RESTRICTION, you can call its user method delocalize(), e.g.
```
$y = $x->delocalize();
```