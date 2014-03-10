This page lists the new pixel and cluster types which have been introduces by the extended geometry framework.

# Pixel Types
## EUTelGenericSparsePixel
Inherits from `EUTelBaseSparsePixel`. This pixel stores following information: X-index, Y-index, signal, time. The `EUTelGenericSparseDataImpl` template offers template specialisation for interfacing `IMPL::TrackerDataImpl` objects which store the information in the LCIO framework via the pixel class.

## EUTelGeometricPixel
Inherits from `EUTelGenericSparsePixel`. Stores the same information as the above pixel, but additionally the spatial X-position and Y-position, as well as information on the pixel dimensions, X- and Y-boundary. Again a `EUTelGenericSparseDataImpl` allows interfacing LCIO tracker data.

# Cluster Types
## EUTelGenericSparseClusterImpl
This class inherits from `EUTelSimpleVirtualCluster`. This is NOT `EUTelSimpleCluster`, which was used in the old cluster classes. Therefore many processcors which used this will have to be adapted. This cluster implementation offers methods to get dimensions in pixel index space as well as in geometrical space.

# Interfacing Sparse Data
## EUTelGenericSparseDataImpl
This template class allows to either interface data stored compliant with `EUTelGenericSparsePixel` or `EUTelGeometricPixel`. The main work to be done is to correctly read/write the charge vector of LCIO tracker data objects.

The most important methods are `getSparsePixelAt(int index, PixelType* pixel)` and `addSparsePixel(PixelType* pixel)`. Obviously PixelType can be of the same type as the template specialisation, i.e. a `EUTelGenericSparseDataImpl<EUTelGenericSparsePixel>` can get and add `EUTelGenericSparsePixel`s (and same for `EUTelGeometricPixel`). Additionally `EUTelGeometricPixel`s can be pushed onto a `EUTelGenericSparseDataImpl<EUTelGenericSparsePixel>`, meaning that only the X-index, Y-index, signal and time information will be stored. This gets rid of the necessity to downcast the `EUTelGeometricPixel` to an `EUTelGenericSparsePixel` before storing it.