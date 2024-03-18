# Stage 1: Problem and Domain Analysis
## Problem Domain:
- Testing and solving potential issues related to web visualization.
- Testing and solving potential issues related to bandwidth, overtaking, and collisions.

## Preliminary Analysis Observations:
- Vehicles are moving on pedestrian/bicycle paths.
- Lack of multiple lanes, overtaking possibilities (affects the realism of the simulation).
- No verification of the lane status in the event of a potential collision (event registration and vehicle speed reduction).
- The simulation relies solely on the Lane class. Integration of the Road class that includes multiple lanes has not yet been successfully carried out and may cause problems.

## Proposed Solution:
- Integrating bandwidth into web visualization for better readability.
- Creating minimal test scenarios using a small map and a small number of cars (2-3) and observing their execution in the web application.
- Creating other test scenarios that do not include bandwidth to verify the correctness of the web visualization in the current version of the simulator.
