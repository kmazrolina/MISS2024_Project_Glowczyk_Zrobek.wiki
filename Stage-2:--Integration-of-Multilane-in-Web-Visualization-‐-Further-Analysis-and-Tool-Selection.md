The web visualization now supports multilane feature ([see commit in Gitlab](https://gitlab.ii.agh.edu.pl/g/ncn-scat/HiPUTS/-/commit/39a27283e162c734644153109570b1aa0a7f9460)). 

We have also included information about `roadID` and `laneID` into car info pop-up window and have **implemented car position shift** in order to better visualize their position on the road ([see commit in Gitlab](https://gitlab.ii.agh.edu.pl/g/ncn-scat/HiPUTS/-/commit/d581d247a4320dd4fbe7f38919cdec2f00f4f30b)). 


Following issues can be observed in the current visualization:
1. **Cars are driving against direction of the traffic.** One way roads and lanes are not respected. 
2. **The previous web-visualization version supported car respawn for debugging purposes.** After number of simulation steps all cars drive out of the map, which is more realistic, however is it not ideal for debugging purposes. 
3. **OSM does not include visualization of lanes.** Only roads are graphically mapped. The zooming is also limited so the observation of car behavior on lanes is hindered.

## Proposed Solutions:


## Tools:
### JOSM
https://josm.openstreetmap.de/wiki/Styles/Lane_and_Road_Attributes


### OSM Lane Visualizer
https://osm.mueschelsoft.de/cgi-bin/render.pl?relref=A%204&start=1&country=de
https://github.com/mueschel/OSMLaneVisualizer?tab=readme-ov-file