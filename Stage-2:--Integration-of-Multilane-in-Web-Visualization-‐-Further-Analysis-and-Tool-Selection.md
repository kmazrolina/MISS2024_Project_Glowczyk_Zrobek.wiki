The web visualization now supports multilane feature ([see commit in Gitlab](https://gitlab.ii.agh.edu.pl/g/ncn-scat/HiPUTS/-/commit/39a27283e162c734644153109570b1aa0a7f9460)). 

We have also included information about `roadID` and `laneID` into car info pop-up window and have **implemented car position shift** in order to better visualize their position on the road ([see commit in Gitlab](https://gitlab.ii.agh.edu.pl/g/ncn-scat/HiPUTS/-/commit/d581d247a4320dd4fbe7f38919cdec2f00f4f30b)). 

![Zrzut ekranu 2024-04-7 o 11 36 40](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/590cef45-5cd8-4217-885b-3466becfab0e)
![Zrzut ekranu 2024-04-7 o 14 05 12](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/c95ccc59-ccb0-46a7-a82c-896a704d6f64)



Following issues can be observed in the current visualization:
1. **Cars are driving against direction of the traffic.** One way roads and lanes are not respected. This issue existed also with previous version of the visualization.

![Zrzut ekranu 2024-04-7 o 12 33 01](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/4dcc5308-c2e7-4f9b-8312-7bda4186a25f)
![Zrzut ekranu 2024-04-7 o 14 06 05](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/19977ec3-1b9d-49ea-b83b-bd315ff880fa)


2. **The previous web-visualization version supported car respawn for debugging purposes.** After number of simulation steps all cars drive out of the map, which is more realistic, however is it not ideal for debugging purposes. 
3. **OSM does not include visualization of lanes.** Only roads are graphically mapped. The zooming is also limited so the observation of car behavior on lanes is hindered.
4. **Incorrect Road Mapping**. During the simulation, warnings were observed regarding incorrect road mappings in the simulation graph. This issue is evidenced by warning messages in the logs, suggesting that road connections are not accurately reflected compared to the actual road structure or the expectations of the algorithm. Such a situation can lead to navigation errors for cars and other issues related to the simulation logic.

## Proposed Modifications to Multilane Traffic Visualization
1. Exploring zooming options for better illustrating lanes and their traffic as currently even with maximal zoom it is diffcult to observe car behavior on multiple lanes. 
2. Creating additional page or window for lane visualization.
3. Tracing individual cars to observe their lane changing behavior.
 
## Proposed Solutions For Cars Driving out of the map
1. Implement Boundary Detection: Incorporate a boundary detection algorithm that prevents cars from moving beyond the edges of the simulation map. When a car approaches the boundary, the algorithm should guide it to either turn away or stop before the edge.
2. Map Looping Functionality: For simulations where continuous driving is necessary, introduce map looping, where a car exiting the map on one side re-enters on the opposite side. This simulates a world where roads are interconnected in a loop.
3. Dynamic Path Correction: Develop a system that dynamically adjusts a car's trajectory as it approaches the map edge. This could involve recalculating paths to steer the car towards the center of the map, ensuring cars remain within the simulation bounds.
## Proposed Solutions For Cars Driving Against the traffic
1. Traffic Flow Rules Enforcement: Implement traffic rule enforcement within the simulation to prevent cars from driving against traffic. This could involve pathfinding algorithms that recognize and adhere to the directionality of roads.
2. Directional Path Checks: Before a car enters a new path or changes lanes, introduce checks to ensure the path complies with the direction of traffic. This prevents cars from accidentally entering lanes facing the opposite direction.
3. Visual Cues and Warnings: Provide visual cues or warnings for cars attempting to move against traffic, similar to real-world road signs. This could be coupled with an automatic correction mechanism that redirects the car back into the correct flow of traffic.

## Tools:
### [JOSM](https://josm.openstreetmap.de/wiki/Styles/Lane_and_Road_Attributes)
JOSM is an extensible editor for ​OpenStreetMap. It supports loading GPX tracks, background imagery, and OSM data from local sources as well as from online sources and allows to edit the OSM data (nodes, ways, and relations) and their metadata tags. The edited data can be exported in GPX format. JOSM could be used in this project to draw lanes on the map, as they are currently not visualized.

#### [Lane and Road Attributes JOSM Style](https://josm.openstreetmap.de/wiki/Styles/Lane_and_Road_Attributes) 
The style Lane and Road Attributes visualizes, amongst others, a variety of lane-dependent tags directly while editing, and also detects some common tagging mistakes like e.g. inconsistent number of lane-dependent values. The image below shows a [oneway](https://wiki.openstreetmap.org/wiki/Key:oneway)=yes road tagged with the keys [turn:lanes](https://wiki.openstreetmap.org/wiki/Key:turn)=*, [width:lanes](https://wiki.openstreetmap.org/wiki/Key:width)=* and [placement](https://wiki.openstreetmap.org/wiki/Key:placement)=*. 
![image](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/fa85b809-7328-4132-8fa5-555d252fdf3e)

### [GPX](https://www.manuelkruisz.com/blog/posts/gpx-maps-react)
GPX files are used to track a variety of sports and activities. When we take a look under the hood, we see that they use a simple XML based schema. Such files can easily be rendered in a React application.
![image](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/1f0b487a-a1cb-4b88-bdd6-55d23c9edf68)

Perhaps this format could allow for drawing lanes on the osm map. 

### [OSM Lane Visualizer](https://osm.mueschelsoft.de/cgi-bin/render.pl?relref=A%20660&start=1&country=de)
[Avaliable on github.](https://github.com/mueschel/OSMLaneVisualizer?tab=readme-ov-file). It is a tool available to visualize and check OpenStreetMap data. It detects very wide range of data like [lanes](https://wiki.openstreetmap.org/wiki/Key:lanes)=*, [destination](https://wiki.openstreetmap.org/wiki/Key:destination)=*, [turn](https://wiki.openstreetmap.org/wiki/Key:turn)=* and subkeys, for entire list see [interpreted-tag](https://github.com/mueschel/OsmLaneVisualizer#interpreted-tags). Currently it only supportsdata from Germany and Belgium. Possibly, it could be addapted for Polish roads and used in this project. 
![Zrzut ekranu 2024-04-7 o 13 41 30](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/0e914b46-8d77-4f5e-9fcd-347760bb1135)

### React components and libraries
#### [react-quick-pinch-zoom](https://www.npmjs.com/package/react-quick-pinch-zoom)
A react component that lets you zooming and dragging on any DOM element using multi-touch gestures on mobile devices and mouse-events\wheel on desktop devices. Based on this module [manuelstofer/pinchzoom](https://github.com/manuelstofer/pinchzoom). It could be used to better visualize cars driving on lanes as current zooming is limited.
#### [react-map-interaction](https://www.npmjs.com/package/react-map-interaction)
Add map like zooming and panning to any React element. This works on both touch devices (pinch to zoom, drag to pan) as well as with a mouse or trackpad (wheel scroll to zoom, mouse drag to pan).
#### [react-magnifier](https://www.npmjs.com/package/react-magnifier)
Allows different files for large image and magnifying glass (e.g. thumbnail and high-resolution image).
#### [Component Tracking](https://medium.com/@sanishkr/react-components-tracking-impressions-and-clicks-2fc9af1cc2c)
Tools that could allow for tracking a fragment of a map that one chosen car is currently on, with enhanced zoom would significantly improve debugging and car behavior understanding. 


