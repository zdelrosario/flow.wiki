# ToDo List:
## Critical Path
### On Deck
* ~~Fix tuple storage/access~~
* ~~Implement cell object (references nearby points)~~
* ~~Implement euler flux~~
* ~~Create visualization script~~
* ~~Handle boundary conditions neumann & dirichlet~~, probably don't need periodic
* Implement dual grid
* Implement viscous flux
* Verify euler flux

### Up Next
* Pass grid mapping (math expression handling)
* Compute transform matrix
* Modify visualization script to compute boundary layer properties

## Optional
* Implement cell iterator via boost::iterator_facade (http://wordaligned.org/articles/boost-iterator-facade)
* Compute cell properties (area, edge normals, edge lengths)