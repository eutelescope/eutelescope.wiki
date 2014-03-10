# Pixel Types
## EUTelGenericSparsePixel
Inherits from 'EUTelBaseSparsePixel'. This pixel stores following information: X-index, Y-index, signal, time. The 'EUTelGenericSparseDataImpl' template offers template specialisation for interfacing `IMPL::TrackerDataImpl` objects which store the information in the LCIO framework via the pixel class.

## EUTelGeometricPixel
Inherits from `EUTelGenericSparsePixel`. Stores the same information as the above pixel, but additionally the spatial X-position and Y-position, as well as information on the pixel dimensions, X- and Y-boundary. Again a `EUTelGenericSparseDataImpl` allows interfacing LCIO tracker data.

# Cluster Types
## EUTelGenericSparseClusterImpl
This class inherits from `EUTelSimpleVirtualCluster`. This is NOT `EUTelSimpleCluster`, which was used in the old cluster classes. Therefore many processcors which used this will have to be adapted. This cluster implementation offers methods to get dimensions in pixel-index-space as well as in geometrical space.

# Interfacing Sparse Data
## EUTelGenericSparseDataImpl