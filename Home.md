# ToDo List:
## Critical Path
### On Deck
* ~~Fix tuple storage/access~~
* ~~Implement cell object (references nearby points)~~
* ~~Implement euler flux~~
* ~~Create visualization script~~
* ~~Handle boundary conditions neumann & dirichlet~~, probably don't need periodic
* ~~Implement viscous flux using dual grid~~
* ~~Grid stretch fore and aft of plate~~
* ~~Implement more BC handling -- see McCormack Ch12~~
* ~~Complete RK4~~
* Implement stopping criterion (L-infty norm on fluxes?)
* Debug all fluxes

### Up Next
* Pass grid mapping (probably a functor)
* Compute transform matrix
* Modify visualization script to compute boundary layer properties

## Optional
* Implement cell iterator via boost::iterator_facade (http://wordaligned.org/articles/boost-iterator-facade)
* Compute cell properties (area, edge normals, edge lengths)