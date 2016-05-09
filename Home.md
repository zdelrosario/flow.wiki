# ToDo List:
## Critical Path
### On Deck
* ~~Fix tuple storage/access~~
* ~~Implement cell object (references nearby points)~~
* ~~Implement euler flux~~
* ~~Create visualization script~~
* ~~Handle boundary conditions neumann & dirichlet~~, probably don't need periodic
* Debug euler flux (weird around lower boundary)
* Implement dual grid
* Implement viscous flux
* Implement more BC handling -- Riemann invariants for wave handling
* Complete RK4

### Up Next
* Pass grid mapping (probably a functor)
* Compute transform matrix
* Modify visualization script to compute boundary layer properties

## Optional
* Implement cell iterator via boost::iterator_facade (http://wordaligned.org/articles/boost-iterator-facade)
* Compute cell properties (area, edge normals, edge lengths)