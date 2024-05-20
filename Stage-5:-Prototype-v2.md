## Road directionality and Duplication of roads


## Incorrect connections
Superfluous connections of nodes located far from one another, not being connected by a road in osm, had been however drawn on the map. ✨ **This issue has been resolved** by reviewing the strategies of graph connectivity corrections. Three strategies have been implemented. One of them can be chosen by modifying `model_settings.json` file.

### Indirect Bridges Connect Fixer 
This strategy connect weakly connected components of the graph. It takes all wcc pairs and retrieves their node representatives with the closest distance. It then creates two edges in different directions between all pairs of nodes and adds them to the graph. This strategy was **causing the drawing of fake roads** on the map.

![Zrzut ekranu 2024-05-20 o 00 59 36](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/2435509c-65f7-477f-a197-4f73b881623c)

### Direct Bridges Connect Fixer
This strategy detects strongly connected components and all external edges pointing to given scc. Then it created bridges by reversing external edge, only one for single scc. When multiple external edges are pointing one scc - one with minimum length is chosen for bridge. Effectively it creates multiple non-existing lanes in reversed direction which causes **driving against the traffic**. Therefore this strategy is not recommended. 
![Zrzut ekranu 2024-05-20 o 01 00 26](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/05b07698-c8e3-48f4-ab43-4953ee7f8b82)

### 👉 By Weakly Connected Component Largest Connect Fixer
This strategy leaves only the largest weakly connected component in the graph. It is **recommended for the proper functioning of the web visualization**.

![Zrzut ekranu 2024-05-20 o 00 53 22](https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/121491288/62b985f4-3775-4c11-8c41-9acaf21ac155)

## Road duplications

In the case of roads with more than two lanes in one direction, subsequent road sections were created from the inside that were not originally on the map.

### AddReversersOnDeadsEndsFixer
The bug fix involved modifying the AddReversersOnDeadsEndsFixer code. Originally, this code reversed each edge and added it without checking whether its inverse existed. The bug was fixed by adding the edgeExists method. The edgeExists method checks if there is an edge that goes from targetNode to sourceNode, which means that an edge in the opposite direction already exists.
Here we also use the getSource and getTarget methods to obtain the source and target nodes of the edges, and getOutgoingEdges with targetNode which checks whether any of these edges has a sourceNode as a target.

Before modification:
<img width="875" alt="Zrzut ekranu 2024-05-20 o 06 34 52" src="https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/147281323/62aa1985-f718-4d65-b07b-b6de8b530abb">

After modification:
<img width="875" alt="Zrzut ekranu 2024-05-20 o 06 35 58" src="https://github.com/kmazrolina/MISS2024_Project_Glowczyk_Zrobek/assets/147281323/136a6fd0-63fc-429e-b5f5-c36b6ec2b382">
