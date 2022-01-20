# Pathfinding

Euphonium utilizes the A* Algorithm for pathfinding. The idea is to find the most efficient path from the current
player position to the destination "target" block and move the player to each block "node."

## State Diagram
Pathfinding:

![EventDiagram](Pathfinding%20State%20Diagram.png)

Player Movement Handler:

![Pathfound](Pathfound.png)

## Issues
Currently, the issue is moving a player from its current position to a target block. Right now, the goal is to make
an arbitrary list of nodes and use it to test if the player can reach those nodes. The step after is to implement
the A* algorithm and use the algorithm's results to produce a path for the player to walk on.

