# Introduction

## Interfacing Telescope Geometry

Do not include GEAR headers in your processor, do not use GEAR directly! The GEAR files must be interfaced via the `EUTelGeometryTelescopeGeoDescription`. It is implemented as a singleton (let's not have a fundamental discussion on how bad this is) and needs to be initialised via:

```
geo::gGeometry().initializeTGeoDescription(EUTELESCOPE::GEOFILENAME, EUTELESCOPE::DUMPGEOROOT);
``` 

while including `#include "EUTelGeometryTelescopeGeoDescription.h"`

## Interfacing LCIO Collections
## Interfacing Raw Pixel Data
## CellID Decoding
 