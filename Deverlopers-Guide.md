# Introduction

## Interfacing Telescope Geometry

Do not include GEAR headers in your processor, do not use GEAR directly! The GEAR files must be interfaced via the `EUTelGeometryTelescopeGeoDescription`. It is implemented as a singleton (let's not have a fundamental discussion on how bad this is) and needs to be initialised via:

```
geo::gGeometry().initializeTGeoDescription(EUTELESCOPE::GEOFILENAME, EUTELESCOPE::DUMPGEOROOT);
``` 

while including `#include "EUTelGeometryTelescopeGeoDescription.h"` Once this is done, you can get the instance via `geo::gGeometry()` and use it to call the class' methods. E.g. call `auto sensorIDVec = geo::gGeometry().sensorIDsVec()` to obtain all sensor IDs present in the set-up. TODO: Document all functionality of EUTelGeometryTelescopeGeoDescription. 

## Working with Sparse Data

In EUTelescope we call raw pixel data sparse data. Such raw data can consist of several fields containing different values depending on your read out device. Typically, you end up with something like x- & y-indices, charge (in DAC units for example) and possibly other fields like time etc. 

## Interfacing Raw Pixel Data
## CellID Decoding
 