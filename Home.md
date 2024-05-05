Welcome to the AlgoWizardry wiki! This is my personal side project for my Y1 summer where I want to publish a minimum viable product(MVP) to test a prototype for a game to teach key computing concepts I have learnt in CS1231S and soon CS2040S. Here I will be documenting my journey to relearn game development and also apply the formal knowledge I gained at NUS.

### Product Features (Graphs + pathfinding algorithms)
    1. Kruskal’s algorithm: Maintenance task of the city’s magic barrier, you have a map of the city’s critical points (vertices). Without making a loop (circuit), redraw the magic lines to create the most efficient path (MST)
    2. Prim’s algorithm: Same scenario as kruskal’s except that instead of re-drawing, we remove expensive edges.
    3. DFS & BFS (graph permutation): Tutorial task, cavern points all have random cost of traversal. Just explore and accumulate the cost of the traversal. Note that length doesn’t mean optimal
        1. Oops, we were gonna learn djikstras but we need urgent deployment.
    4. Djikstra’s algorithm: Rescue task, you are deployed to a cavern with a map that also contains the positions of all the adventurers (vertices and edges with cost). Plot out the optimal path so you can gather them all and teleport back to safety.
        1. Reveal after first completion that what they did was djikstra’s algorithm.