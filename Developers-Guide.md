# Introduction

## Processor Parameters

Every processor has parameters. `Marlin` provides the interface so that parameters can be parsed from the steering files to the executed code. There are a total of four possible parameters:

A mandatory parameter:
```
template<class T >
void 	registerProcessorParameter (const std::string &name, const std::string &description, T &parameter, const T &defaultVal, int setSize=0)
```
For collections there are two functions for a single input and output collection, and for for mutliple input collections:
```
void 	registerInputCollection (const std::string &type, const std::string &name, const std::string &description, std::string &parameter, const std::string &defaultVal, int setSize=0)

void 	registerOutputCollection (const std::string &type, const std::string &name, const std::string &description, std::string &parameter, const std::string &defaultVal, int setSize=0)

void 	registerInputCollections (const std::string &type, const std::string &name, const std::string &description, StringVec &parameter, const StringVec &defaultVal, int setSize=0)
```
And ultimately an optional parameter:
```
template<class T >
void 	registerOptionalParameter (const std::string &name, const std::string &description, T &parameter, const T &defaultVal, int setSize=0)
```
The important part to notice is the templated structure of this code, no silent narrowing will take place:
```
registerOptionalParameter (fooBar, "A sample parameter [foo units]", _myFloatPar, 0.);
```
Assuming that `_myFloatPar` is a reference to a `float` type, this will result in a compilation error. There are two proper solutions, either we want the parameter to be a double anyway:
```
registerOptionalParameter (fooBar, "A sample parameter [foo units]", _myDoublePar, 0.);
```
or we initialise the default value as a float:
```
registerOptionalParameter (fooBar, "A sample parameter [foo units]", _myFloatPar, 0.f);
```
There is no need for any cast in the options. **Don't do**:
```
registerOptionalParameter (fooBar, "A sample parameter [foo units]", _myFloatPar, static_cast<float>(0.));
```
or anything like this.

Parameter names should be in lower camel case, _forExampleLikeThis_ or as in the example _fooBar_. The description has to include a _[unit]_.

## Interfacing Telescope Geometry

Do not include GEAR headers in your processor, do not use GEAR directly! The GEAR files must be interfaced via the `EUTelGeometryTelescopeGeoDescription`. It is implemented as a singleton (let's not have a fundamental discussion on how bad this is) and needs to be initialised via:

```
geo::gGeometry().initializeTGeoDescription(EUTELESCOPE::GEOFILENAME, EUTELESCOPE::DUMPGEOROOT);
``` 

while including `#include "EUTelGeometryTelescopeGeoDescription.h"` Once this is done, you can get the instance via `geo::gGeometry()` and use it to call the class' methods. E.g. call `auto sensorIDVec = geo::gGeometry().sensorIDsVec()` to obtain all sensor IDs present in the set-up. TODO: Document all functionality of EUTelGeometryTelescopeGeoDescription. 

## Working with Sparse Data

In EUTelescope we call raw pixel data sparse data. Such raw data can consist of several fields containing different values depending on your read out device. Typically, you end up with something like x- & y-indices, charge (in DAC units for example) and possibly other fields like time etc.

The back-end framework (LCIO) is totally oblivious to those types, it is EUTelescope which offers classes to interface this data correctly. For this, there are classes describing pixel types (i.e. which fields your pixel has - e.g. x, y, charge and so on) as well as an interface which takes the raw LCIO object and extracts the EUTelescope pixel classes. The information which pixel type is stored in the LCIO data is encoded (as something meta-data like) in the CellID fields.

The two pixel types you definitely should know about are: `EUTelBaseSparsePixel` as well as `EUTelGenericSparsePixel`. While the first one is a purely virtual base class from which all pixels need to derive, the second one is the actual generic pixel type to be used in the default case. This at least ist the technical part - de facto, you should view `EUTelBaseSparsePixel` as the base type in EUTelescope and just keep in mind that the even more base class is there for historic reasons (mainly for also dealing with non zero-supressed data). I.e. if you implement your own pixel, derive from `EUTelGenericSparsePixel` like it is done in the case of `EUTelGeometricPixel`. This philosophy is also reflected in the way the LCIO interface works - it will treat `EUTelGenericSparsePixel` as the default pixel type.

To access this data, obtain a pointer (TODO: should be reference) to the corresponding LCIO `TrackerDataImpl` object and pass it to the constructor of `EUTelTrackerDataInterfacerImpl<T>` with `T` resolved to the used pixel type. There will be two cases which you should differentiate: either `T` should be determined at runtime or your processor knows at compile time which pixel type it will work with. Please note, at some point you (or some factory) have to instantiate the correct `EUTelTrackerDataInterfacerImpl<T>` - even if you only want to work with the base `EUTelGenericSparsePixel`, you need to instantiate the correct `EUTelTrackerDataInterfacerImpl<T>` for the used pixel type. **There is no compile time checking possible and you as the developer are responsible to perform some type of run-time check.** This issue arises as we write data to disk and only when retrieving it we construct the objects at run-time, any RTTI is lost! Neither LCIO nor EUTelescope currently provide an inherently safe mechanism to retrieve the correct type.

However, EUTelUtility provides following function: `std::unique_ptr<EUTelTrackerDataInterfacer> getSparseData(IMPL::TrackerDataImpl* const data, SparsePixelType type)` which will return a `std::unique_ptr<EUTelTrackerDataInterfacer>` which acts as a base class for the various `EUTelTrackerDataInterfacerImpl<T>`.

### Reading Data

Let's discuss the two cases which you typically encounter where you will want to loop over your sparsified pixels. Either you want a generic processor which just sees all the pixels as `EUTelGenericSparsePixel`. For example you simply might be interested if pixel x|y is in the event, regardless of the actual pixel type. Generic processors for example for noise treatment do such tasks.

```
auto trackerData = dynamic_cast<TrackerDataImpl*>( pulseData->getTrackerData() );
CellIDDecoder<TrackerDataImpl> trackerDecoder ( EUTELESCOPE::ZSCLUSTERDEFAULTENCODING );
int pixelType = trackerDecoder(trackerData)["sparsePixelType"];

auto sparseData = Utility::getSparseData(trackerData, pixelType);
auto const & basePixelPtrVec = sparseData->getBasePixelPtrVec();

for(auto const & pixel: basePixelPtrVec) {
   ... //do work
}
```

## Interfacing Raw Pixel Data
## CellID Decoding
 