## Coordinates: which ones, how many, when...

The different types of coordinates used in polymake can be pretty confusing. This section explains, what kind of coordinates are used in a-tint and what terminology is applied to them.

### Rule 1: Everything is tropically homogenous

All cycles, functions, etc. are defined on tropical homogeneous (or projective) coordinates. I.e. they live in R^n modulo (1,..,1). (henceforth called the *tropical projective torus*) So the point (1,2,3) is the same as the point (0,1,2). 

### Leading coordinates

As for polytopes, the coordinates of tropical cycles have an additional leading coordinate to distinguish between vertices and unbounded rays. The mathematical idea behind this is that, given a polyhedral complex P in R^n, one takes a copy of it and embeds it at x_0 = 1 in R^(n+1). Then one takes the cone over it. The resulting rays have exactly the coordinates described above.