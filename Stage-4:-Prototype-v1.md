# New Features - Show map & Search Lane & Lane information

### **Show Map Toggle**: 
This feature allows users to turn the map background on or off. With the background map turned off, users can focus solely on the drawn graph of the road network. This is useful when you need to closely examine specific road segments without the distraction of map details.

![image](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/147281323/4ce4032f-75c4-48f7-bfd4-57804bc5d8a5)
![image](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/147281323/d8022712-9efe-41ad-99e9-5e06112f33dd)

### **Search Lane**: 
A new tool in this prototype lets users find specific roads using a lane ID. This feature speeds up the process of locating and analyzing sections of the road network.

![image](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/147281323/e77ce711-c873-42ad-a6e3-3e1f8679e21b)

### **Road Segment Highlighting**: 
When a user clicks on a road in the visualization, that segment is highlighted, making it visually distinct from other parts of the network. This allows for easier tracking and selection in complex road systems.
### **Dynamic Information Display**: 
Upon selecting a road segment, a popup appears displaying detailed information about that segment.
 
This includes:

- Lane ID: Unique identifier for the lane.
- Road ID: Identifier for the road to which the lane belongs.
- Number of Lanes: Total lanes in that road segment.
- Neighboring Lane Information: Indicates whether there is an adjacent lane to the left, enhancing understanding of the road's layout.

![image](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/147281323/64aa31dc-635d-4b59-8267-7cb494abe814)

# Analysis and observations regarding road directionality

- All roads are one-way. The lane in the opposite direction must therefore be on a separate road.

- Two cars can travel in one lane in both directions on a one-way road.

- Duplicates of roads are created with the same RoadID but different LaneIDs. The osm tags only mention what street the road fragment was assigned to. Later, in the report after starting the application, you can see copies of these roads. Initial hypothesis: incorrect tag interpretation logic from OSM.

- The program makes the problematic assumption that, an edge is created for each road segment between two nodes. If the road is not one-way, an edge in the opposite direction is additionally created, simulating two-way traffic. Initially, it can be assumed that it may affect the movement of cars against the direction of traffic.

- Even though there is a left lane, information about the lack of a left neighbor appears.

- In the case of additional lanes being created along the entire map, illogical lanes disappeared after commenting out MapConnectivityCorrector.

- All tests that were originally in the program work properly thanks to minor corrections.

## Case studies

### Shadowed one-way lanes 
Search lane tool allowed for discovering superfluous lanes going against the traffic. As can be seen in the example below they are hidden beneath lanes going in the proper direction. We've discovered that during internal model creation from osm data one way lanes are duplicated to have a mirror lane in the opposite direction, that is however located in the same place on the map (has the same start and end point coordinates). 
![search_lane](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/fe756275-3999-4d20-9007-b4f5d34f1407)


This can also be observed as the true lanes and the superfluous lanes shadow each other in random order (regarding z-index). For example below lanes on the road seemingly change direction, as the nodes seem to be orderd in the following way:

>  1895872652 --->  1987722478 <--- 3135017276 ---> 4995253680

Where correct order should be:

>  1895872652 --->  1987722478 ---> 3135017276 ---> 4995253680


This can also be explained by *fake-against-the-traffic-lanes* rendering either on top or underneath the real lanes. 

 
![lanes_wrong_direction](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/ec08ff2c-e281-4ab3-a82a-ab5e3596f970)

