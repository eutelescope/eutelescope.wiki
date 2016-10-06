# Introduction

## Interfacing Telescope Geometry

Do not include GEAR headers in your processor, do not use GEAR directly! The GEAR files must be interfaced via the `EUTelGeometryTelescopeGeoDescription`. It is implemented as a singleton (let's not have a fundamental discussion on how bad this is) and needs to be initialised via:

```
geo::gGeometry().initializeTGeoDescription(EUTELESCOPE::GEOFILENAME, EUTELESCOPE::DUMPGEOROOT);
``` 

while including `#include "EUTelGeometryTelescopeGeoDescription.h"` Once this is done, you can get the instance via `geo::gGeometry()` and use it to call the class' methods. E.g. call `auto sensorIDVec = geo::gGeometry().sensorIDsVec()` to obtain all sensor IDs present in the set-up. TODO: Document all functionality of EUTelGeometryTelescopeGeoDescription. 

## Working with Sparse Data

In EUTelescope we call raw pixel data sparse data. Such raw data can consist of several fields containing different values depending on your read out device. Typically, you end up with something like x- & y-indices, charge (in DAC units for example) and possibly other fields like time etc.

The back-end framework (LCIO) is totally oblivious to those types, it is EUTelescope which offers classes to interface this data correctly. For this, there are classes describing pixel types (i.e. which fields your pixel has - e.g. x, y, charge and so on) as well as an interface which takes the raw LCIO object and extracts the EUTelescope pixel classes. The information which pixel type is stored in the LCIO data is encoded (as something meta-data like) in the CellID fields.

The two pixel types you definitely should know about are: `EUTelBaseSparsePixel` as well as `EUTelGenericSparsePixel`. While the first one is a purely virtual base class from which all pixels need to derive, the second one is the actual generic pixel type to be used in the default case. This at least ist the technical part - de facto, you should view `EUTelBaseSparsePixel` as the base type in EUTelescope and just keep in mind that the even more base class is there for historic reasons (mainly for also dealing with non zero-supressed data). I.e. if you implement your own pixel, derive from `EUTelGenericSparsePixel` like it is done in the case of `EUTelGeometricPixel`.
This philosophy is also reflected in the way the LCIO interface works - it will view `EUTelGenericSparsePixel` as the default pixel type.

When ... 


## Interfacing Raw Pixel Data
## CellID Decoding
 