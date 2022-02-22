# Pathfinding

Euphonium utilizes the A* Algorithm for pathfinding. The idea is to find the most efficient path from the current
player position to the destination "target" block and move the player to each block "node."

## State Diagram
Pathfinding:

![EventDiagram](Pathfinding.png)

Player Movement Handler:

![Pathfound](Pathfound.png)

Pathfinding works by feeding coordinates to the A* algorithm. The algorithm then provides the best possible path as a list of blocks, avoiding dangerous blocks, such as lava, gravel, and magma blocks. The player then moves from its current position to the next, checking if it has arrived at the next block before moving to the next block. An input handler controls the mouse and keyboard inputs, and eventually, I will add a feature that will "kill" this operation.

