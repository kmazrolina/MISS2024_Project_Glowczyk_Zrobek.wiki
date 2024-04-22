# Lane Visualization in Web Application

Visualization of lanes on roads has been added to web application using `React Leaflet <Polyline/>` ([see this commit](https://gitlab.ii.agh.edu.pl/g/ncn-scat/HiPUTS/-/commit/464fda27d9334574ae7432f674a293e24d078594)). Lane start and end coordinates are rendered based on road start/end coordinates. Then lane is shifted by a vector perpendicular to the road (aka line between start and end point). The vector is of length `x * ~0.5m` where x depends on the lane order among other lanes counting from the left lane. 

![Zrzut ekranu 2024-04-20 o 17 36 41](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/bd7192a4-29e3-402e-9b5b-1e89d4df121e)

## Main Issues and Bugs

### Incorrect road placement ([see issue in Gitlab](https://gitlab.ii.agh.edu.pl/g/ncn-scat/HiPUTS/-/issues/183))
Drawing of the lines based on road coordinates revealed cases of incorrect road placement. Further investigation where the bug is rooted is needed. 
<img src='https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/dc7db402-cd4d-4b3d-846d-22c018572254' alt="lanes not correctly placed" width="500">

#### Possible weak spots:
* Osm data not containing enough info about lanes or containing corrupted data

> It is plausible that this is the case because in the previous version of the visualization the same error could be observed, while there was no lane coordinate calculation, nor road coordinate data was passed to web application. Only car position data was sent do react app. Therefore the cars are probably not correctly placed on the map in the first place.
> 
> <img src='https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/60c01563-0d47-41a7-85b7-39dff4e41e23' alt="lanes not correctly placed in visualization v1" height="400">



* Lane coordinate calculation
* Rendering in web visualization



### Cars driving against the traffic

The cause of this issue is yet to be investigated.
![image](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/147281323/1dce7d2f-25a2-48f2-8064-f84eb5fa5bf3)

# Explored tools

### JOSM
JOSM is a great tool for editing osm data. It is a graphical interface that offers amongst other map visualization style that covers lanes including turnlanes. We've explored the possibilities of this tool successfully rendering a map with lanes clearly drawn. However initial research on JOSM integration in React yielded no meaningful results. JOSM is primarily for editing rather than displaying ([see this post](https://www.reddit.com/r/openstreetmap/comments/bq6eqq/is_there_a_best_way_to_integrate_josm_into_my_own/)).

<img src='https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/39495090-8bbb-4b03-b492-b194faeb8bca/' alt="josm" width="500">
<img src='https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/555abb8d-752b-46d7-a2dd-b8ec0f3cd3ed' alt="josm" width="500">



# Further directions
🐛  Fixing bugs: **cars driving against traffic** & incorrectly drawn lanes

🔧  Exploring and applying new tools: 
* Adding more extensive zooming to the visualization
* Single car tracking
* [optional] Attempt to integrate JOSM

📋 Adding debug message to lanes in lane visualization

📋 Testing lane visualization with map generator for > 2 lanes
 
