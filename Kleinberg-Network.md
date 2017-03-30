A *Kleinberg network* is a general model for a [[small world network|small-world topology]].  

A Kleinberg network is built from a lattice connected graph in *d* dimensions, that is, nodes are laid out on a d-dimensional Cartesian grid, with each node connected to all neighbors within [lattice distance](http://en.wikipedia.org/wiki/Taxicab_geometry) p. 

An additional *q* long-range connections are added, such that the probability of a connection from *u* to *v* is proportional to `distance(u,v)^(-1 * a)`, where *a* is a fixed constant.  

Kleinberg shows that such networks are routable in `O(log(n)^2)` time if *a* = *d*.

## See also

* [Jon Kleinberg's page](http://www.cs.cornell.edu/home/kleinber/)

* [Navigation in a Small World, J. Kleinberg](http://www.cs.cornell.edu/home/kleinber/nat00.pdf)

* [The small-world phenomenon: An algorithmic perspective, J. Kleinberg](http://www.cs.cornell.edu/home/kleinber/swn.pdf)
