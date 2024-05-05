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