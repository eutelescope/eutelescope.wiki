### Convention for placing nodes
The TGeoManager is called "Telescope".
The top node for the whole telescope is the `volume_World_1` node, the individual telescope planes are called `volume_SensorID:$ID_1` where $ID is obviously the sensor ID (e.g. volume_SensorID:2_1 for sensor 2) . These planes are silicon planes with the radiation length taken from the GEAR file as well as the plane dimensions. The dimensions are those of the nonsensitive area in the GEAR file.
The next layer is already pixel geometry specific and inserted via the code the users provides via their implementation of the abstract pixel description class. The whole active area is placed inside the `volume_SensorID:$IDis_1` nodes, thus it is required to be of that size or smaller, if any overlap occurs an error should be thrown (TODO: implement this check). The pixel geometry nodes are always placed centrally inside the `volume_SensorID:$ID_1` nodes and for the sake of simplicity there is no intention of changing that (unless there are severe reasons to do so).

### Useful commands for investigating the geometry (to some extent)
When calling `initializeTGeoDescription(std::string& geomName, bool dumpRoot = false)` one can set `dumpRoot = true` which will create a `geomName.root`. You can inspect this file simply via a `TBrowser`. To render the geometry you call:
* `Telescope->GetTopVolume()->Draw()`

This will render the top node (which is `volume_World_1`) without actually rendering the box for this node. To set it visible:
* `Telescope->SetTopVisible(true/false)`

Probably you will miss some of your pixels in the sensor. This is due to the fact, that if a limit of rendered nodes is reached, no deeper nodes will be drawn. To change this you can use:
* `Telescope->GetGeomPainter()->SetVisLevel(depth)`

For `depth=1` you should see the top volume as well as the plane nodes. `depth=2` gives you the active area which is defined in the user specific implementation, if nothing changes between `depth=1` and `2` it is likely that these volumes have the same size as the sensor areas (which is fine). Even larger depths give more and more details. It should be noted that for values larger than the standard one root will get very slow.
 