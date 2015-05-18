## Moduli spaces of abstract rational n-marked curves

### Coordinates

All moduli spaces M_0,n are given in their matroid fan coordinates, i.e. as the bergman fan of K_(n-1), the complete graph on (n-1) vertices. If you want to convert these coordinates to a combinatorial description of a rational curve or the corresponding metric vector, see [[Abstract rational curves|Rational curves]].

### Creation

The moduli spaces M_0,n of abstract rational n-marked tropical curves can be computed using **m0n<Addition>(n)**, where the Addition also determines the coordinate sign.

Note that the number of cones of M_0,n grows in O(n^(n-3)), so the fans become huge very quickly. Computation of M_0,10 took 27 hrs on my office PC with 8x1.2 GHz (no parallelization) and 8 GB RAM and the corresponding polymake file is 80 MB large. Using the number of cones, I estimate that M_0,11 would already take up more than one GB (and any meaningful computation would also take ages on this space).

You can, however, do local computations on larger M_0,n's, (see also [[Local computations]] for what this means technically).

### Local computations on M_0,n ###

a-tint provides a function to create a local picture of M_0,n around given combinatorial types. This allows for computations on parts of M_0,n's that would otherwise be too large. The function is called

* **local_m0n(c1,c2,...)**

and takes an arbitrarily long list of RationalCurve objects (that should all have the same number of leaves). It then computes M_0,n, but locally restricted to the cones that correspond to the combinatorial types of these curves. E.g.:

```
$c = new RationalCurve(N_LEAVES=>13, INPUT_STRING=>"(2,3) + (2,3,4) + (1,12) + (1,2,3,4,12) + (9,10) + (8,9,10) + (11,13) + (8,9,10,11,13)");
$m = local_m0n<Max>($c);
```

computes M_0,13 around the codimension-2 type described above, i.e. $m has only 15 cones instead of 13.749.310.575.

### The space of stable maps

The function **space_of_stable_maps<Addition>(n,d,r)** creates the moduli space of stable maps of rational n-marked curves into a 
 projective torus. It is given as the cartesian product of M_(0,n+d) and R^r,
 where n is the number of contracted leaves, d the number of non-contracted leaves
 and r is the dimension of the target torus. The R^r - coordinate is interpreted as 
 the image of the last (n-th) contracted leaf.
 Due to the implementation of cartesian_product, the projective coordinates are
 non-canonical: Both M_(0,n+d) and R^r are dehomogenized after the first coordinate, then
 the product is taken and homogenized after the first coordinate again.
 Note that functions in a-tint will usually treat this space in such a way that the
 first d leaves are the non-contracted ones and the remaining n leaves are the 
 contracted ones.

### Forgetful and evaluation maps

a-tint can compute two special morphisms that often occur together with moduli spaces: The forgetful map and evalutation maps.

The forgetful map f_I : M_0,n -> M_0,(n-|I|) that forgets all leaves in the set I can be computed as a morphism object via **forgetful_map(n,I)**, where I should be a Set<Int> with elements in {1,...,n}.

The evaluation map on the moduli space of n-marked stable maps M_0,n^lab(R^r,Delta) can be realized as follows: You call **evaluation_map(n,r,Delta,i)**, where
* n = number of marked points in M_0,n
* r = the dimension of the target space of the stable maps
* Delta = the directions of the unbounded edges under the stable maps, given as row vectors in R^r
* i = The marked point that should be evaluated. Should lie in {1,...,n}. Note that in a-tint M_0,n^lab is realized as M_0(n+ |Delta|) x R^r (see above) and the i-th marked point is the |Delta|+i-th leaf in this space. Also note that the R^r-coordinate is just the position of the n-th marked point, i.e. ev_n is just the projection to R^r.

There is a variant **evaluation_map(n,r,d,i)**, which works in the exact same manner but assumes that Delta consists of the standard degree d directions, i.e. e_0 = (1,..,1),e_1,...,e_r all occuring d times.

Both forgetful map and evaluation map are of course returned as Morphism objects.

### Psi-classes

a-tint can compute arbitrary products of psi-classes psi_1^k_1 * ... * psi_n^k_n * M_0,n. It does this by computing curves with appropriate combinatorics, not by acutally intersecting M_0,n with anything, so this computation can also be done for larger n (if the sum of the k_i is large enough). The function is **psi_product<Addition>(k_1,...,k_n)** and returns the Psi-class as a WeightedComplex. There is also a convenience function **psi_class<Addition>(n,i)** that computes the i-th psi-class on M_0,n. 
