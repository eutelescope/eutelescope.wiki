## Introduction
This tutorial explains how you implement your own pixel geometry description in EUTelescope. It will guide you step by step through an example based on an ATLAS four chip pixel layout.
To understand how a pixel layout it is crucial to understand ROOT's geometry library TGeo. Here we try to summarise it briefly, a very detailed introduction is given in Chapter 18[ [pdf]](ftp://root.cern.ch/root/doc/18Geometry.pdf) of the ROOT manual.

## EUTelGenericPixGeoDescr
[EUTelGenericPixGeoDescr](https://github.com/eutelescope/eutelescope/blob/master/include/EUTelGenericPixGeoDescr.h) is the abstract base class for your geometry implementation. In its constructor you have to pass the physical size of the active volume, the pixel count in rows and columns as well as the radiation length.
You have to implement the following two three functions:

```C++ 
void createRootDescr(char const *)
std::string getPixName(int, int)
std::pair<int, int> getPixIndex(char const *)
```

The first one will load the TGeo representation of your pixel layout into the telescope geometry. The secod one will translate a pixel index tuple (_i.e._ x and y index) into the corresponding placed volume (a so called node) and the third is the inverse map of the second one. **The third function is intended to provide analysis features, it currently is not used and thus often not correctly implemented.**


## TGeo
### Mediums and Metarials
Any volume in TGeo needs to have a [TGeoMedium](https://root.cern.ch/root/html/TGeoMedium.html) associated to it, a TGeoMedium requires a [TGeoMaterial](https://root.cern.ch/root/html/TGeoMaterial.html).
### Placement
In TGeo we will place [TGeoVolume](https://root.cern.ch/root/html/TGeoVolume.html)s which correspond to unpositioned volume objects. A very important feature is that we can place volumes within volumes to create a hierachic structure. Such placed volumes are called [TGeoNode](https://root.cern.ch/root/html/TGeoNode.html)s.
We place them by calling [TGeoVolume::AddNode](https://root.cern.ch/root/html/TGeoVolume.html#TGeoVolume:AddNode). 
### Volume Division
To create repeating structures it common to use [TGeoVolume::Divide](https://root.cern.ch/root/html/TGeoVolume.html#TGeoVolume:Divide), _c.f._ the documentation for the specific type annotation. If you want to subdivide the already divided volumes, you can repeatedly call TGeoVolume:Divide:
```C++
TGeoVolume* PixelVolume = _tGeoManager->MakeBox("region1",Si , 10, 9, 0.0125);
//Divide the PixelVolume to create pixels
TGeoVolume* Columns =  PixelVolume->Divide("col", 1 , 80, 0 , 1, 0, "N"); 
Columns->Divide("row", 2 , 336, 0 , 1, 0, "N");
```

Above code will divide the 20x18 mm^2 area into 80 columns and them subsequently into 336 rows. If placed, the path to the corresponding nodes will be `region1_1\col_[1,80]\row_[1,336]` (note that TGeo starts to count at 1). If the `PixelVolume` is placed multiple times, `region1_1` will become `region1_X` where X is incremented for each placement.

## Example: ATLAS Pixel Four Chip Modules
### Introduction

The layout of the ATLAS four chip modules are depicted in the picture below. It is composed of two double chip modules placed on top of each other with a space of 1.58 mm between them. Each double chip modules has 336 rows and 160 columns. The two pixels in the centre are 0.45 mm long (in direction of columns) whereas the remaining ones are 0.25 mm. Every row has a height of 0.05 mm.

![](http://i.imgur.com/emQbdQr.jpg)

Such a sketch should motivate how you build up the hierachic relationship of your sensor. There is no unique way to do so, and usually there is more than one possibility. In our case we will create a volume to hold two double chips, each will consist of two volumes representing the 79x336 "normal" pixels and one volume of two prolonged pixel columns. As these volumes have to be placed within each other, one needs to determine (and indicate) the translations required for the placement.

### Creating the TGeo Volume

We need to implement the three (or two) functions as directed by the EUTelGenericPixGeoDescr. We create a TGeoVolume member variable holding our pixel layout in our constructor. Thus, when implementing `void createRootDescr(char const *)` we will merely need to obtain the correct volume to place it in it.

We initially create the TGeoMaterial and subsequently the TGeoMedium. Despite instantiating these objects on the heap, ROOT will take ownership if they are used and clean them up.

```C++
//Create the material for the sensor
matSi = new TGeoMaterial( "Si", 28.0855 , 14.0, 2.33, _radLength, 45.753206 );
Si = new TGeoMedium("FEI4Silicon",1, matSi);
```

In the next step, we will create all the necessary volumes, namely the one respresenting the entire sensor, one for a double chip and the normal as well as prolonged (centre) pixel areas.

```C++
/* Make a box for the sensitive area
MakeBox takes the half of size in mm as arguments */
plane = _tGeoManager->MakeBox( "sensarea_fei4four", Si, 20.2, 17.59, 0.0125 );

//Create volumes for the double chipe
TGeoVolume* doublechip = _tGeoManager->MakeBox("fei4double",Si, 20.2, 8.4, 0.0125);

//Create volumes for the different regions
TGeoVolume* normalRegion = _tGeoManager->MakeBox("fei4normreg",Si, 9.875, 8.4, 0.0125);
TGeoVolume* centreRegion = _tGeoManager->MakeBox("fei4centreg",Si, 0.45, 8.4, 0.0125);
```

Afterwards the pixel volumes have to be divided according to the required column and row count. The normal region has to be divided into 79 columns and 336 rows. Opposed to that, the centre region only has two columns.

```C++
//Divide the regions to create pixels
TGeoVolume* normalCol =  normalRegion->Divide("col", 1 , 79, 0 , 1, 0, "N"); 
normalCol->Divide("pixel", 2 , 336, 0 , 1, 0, "N");

TGeoVolume* centreCol = centreRegion->Divide("col", 1 , 2, 0 , 1, 0, "N"); 
centreCol->Divide("pixel", 2 , 336, 0 , 1, 0, "N");
``` 

We can use these regions to create a double chip, for this we need to use TGeoVolume::AddNode. As we place the same volume (normalRegion) multiple times, the `copy_no` argument has to be incremented when placing it the second time. Ownership of the [TGeoTranslation](https://root.cern.ch/root/html/TGeoTranslation.html) is again taken by ROOT. The translations correspond to the ones indicated in the picture above. Notice that we only translate in x-direction, as we are in the reference system of the double chip.

```C++
//And place them to make a doublechip
doublechip->AddNode(normalRegion, 1,  new TGeoTranslation(-10.325,0,0));
doublechip->AddNode(centreRegion, 1);
doublechip->AddNode(normalRegion, 2,  new TGeoTranslation(10.325,0,0));
```

Finally we place two double chips (translated in y-direction) to create our four chip module.

```C++
//Place two double chips for a four chip module
plane->AddNode(doublechip, 1, new TGeoTranslation(0,-9.19,0));
plane->AddNode(doublechip, 2, new TGeoTranslation(0,9.19,0));
```

## Implementing `void createRootDescr(char const *)`

Using `_tGeoManager->GetVolume(planeVolume)` we obtain the correct volume in which our pixel layout has to be inserted. 
```C++
void  FEI4FourChip::createRootDescr(char const * planeVolume)
{
  //Get the plane as provided by the EUTelGeometryTelescopeGeoDescription
  TGeoVolume* topplane =_tGeoManager->GetVolume(planeVolume);
  //Finaly add the sensitive area to the plane
  topplane->AddNode(plane, 1);
}
```

## Implementing `std::pair<int, int> getPixIndex(char const *)`

If we now want to obtain our TGeoNode representing a given (by x,y index) pixel, one needs to understand the hierachic and somewhat file system like structure of such nodes. We basically have to determine in which volumes (all of them) our pixel is located. In the given case, the upper most node is always `sensarea_fei4four_1` as this is the plane we created to hold the entire sensor. In the next step we have to decide if we are in the top or bottom double chip, _i.e._ in `fei4double_1` or `fei4double_2`. Subsequently we are either in `fei4normreg_1`, `fei4normreg_2` or `fei4centreg_1` and following this idea we ultimately end up in the node representing a pixel. Note that not every pixel needs to have the same "depth", if we'd only have one prolonged pixel in the centre, we would have only divided this volume once and thus be "missing" an additional step downwards. This does not pose a problem. Furthermore, remember that TGeo starts to count at 1, pixel indices in EUTelescope usually start at 0.

```C++
std::string FEI4FourChip::getPixName(int x, int y)
{
  char buffer [100];
  int doublechip = 1;
  //If y index is larger than 335 then we are on double chip two (the upper one)
  if(y > 335)
  {
    doublechip = 2;
    y -= 336;
  }
  if (x < 79 )
  {
    //in normalRegion_1
    snprintf( buffer, 100, "/sensarea_fei4four_1/fei4double_%d/fei4normreg_1/col_%d/pixel_%d", doublechip, x+1, y+1);
  }
  else if ( x == 79 )
  {
    //in centreRegion_1, col_1
    snprintf( buffer, 100, "/sensarea_fei4four_1/fei4double_%d/fei4centreg_1/col_1/pixel_%d", doublechip, y+1);
  }
  else if( x == 80 )
  {
    //in centreRegion_1, col_2
    snprintf( buffer, 100, "/sensarea_fei4four_1/fei4double_%d/fei4centreg_1/col_2/pixel_%d", doublechip, y+1);
  }
  else
  {
    //in normalRegion_2
    snprintf( buffer, 100, "/sensarea_fei4four_1/fei4double_%d/fei4normreg_2/col_%d/pixel_%d", doublechip, x-80, y+1);
  }
  //Return the full path
  return std::string( buffer ); 
}
```

## Implementing `std::pair<int, int> getPixIndex(char const *)`

**nop nop nop**