CellID fields in LCIO are 64Bit fields used to encode arbitrary information for every entry in a LCIO collection. This means that for example every hit in a TrackerHit collection has this field which can be used to store information belonging to this hit. To understand how this works please take a loot at the underlying data structure: http://lcio.desy.de/v02-04-03/doc/doxygen_api/html/classUTIL_1_1BitField64.html and then come back.
Data is en/decoded in this field via helper classes, the CellIDDecoder and CellIDEncoder. The CellIDEncoders full constructor (the only one) has following signature: ` CellIDEncoder (const std::string &cellIDEncoding, EVENT::LCCollection *col) `. The string is the encoding string as explained in the 64Bitfield Doxygen documentation, the collection is the one which stores the data for which the encoder should be used. The encoding string is additionally stored together with the collection.
For decoding this information the idea is to instantiate one decoder object whenever a collection is "opened". E.g.:

```
LCCollection* col = evt->getCollection( _collectionName );
int numElements = col->getNumberOfElements();
CellIDDecoder<TrackerHitImpl> hitDecoder (col);

for(int i=0; i < numElements; i++)
{
  TrackerHitImpl* hit = dynamic_cast<TrackerHitImpl*>( col->getElementAt(i) );
  std::cout << "Information xyz: " << hitDecoder(hit)["xyz"] << std::endl;
}
```
given that you encoded "xyz" in the collection before. The constructor of the decoder takes either a LCCollection or a string reference. If a string is provided, it must be the encoding string, if a collection is provided, the string written to that collection is used.