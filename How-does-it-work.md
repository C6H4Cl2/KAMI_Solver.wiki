In short, there are 2 main steps.

## Step 1: Convert the board to a graph

1. Find all color blocks.
2. Create a vertex for each of the color blocks.
3. Connect each vertex and its neighbours.

After this convertion, our goal is to reduce the number of vertices to one.


**For example:**

3x3 board

![1](https://user-images.githubusercontent.com/10542217/69937338-607e7300-148f-11ea-9aa0-e67ecf4a6ba3.PNG)

Find 5 color blocks

![2](https://user-images.githubusercontent.com/10542217/69938079-39c13c00-1491-11ea-960d-13adaf921d93.PNG)

Create vertices and edges

![3](https://user-images.githubusercontent.com/10542217/69938082-3c239600-1491-11ea-9c8f-87873a1049de.PNG)


## Step 2: DFS and heuristic algorithms
### Main idea:

```
while not reach the goal:
  Select a vertex V and a color C
  Change the color of V to C

  // V "absorbs" its neighbours who are in color C
  Get all V's neighbours who are in color C => vertices_list
  foreach vertex w in vertices_list:
    Add w's neighbours to V.neighbour_list
    remove w from the graph
```

**For example:**

Select a vertex V

![1](https://user-images.githubusercontent.com/10542217/69939451-c0c3e380-1494-11ea-9822-3bf1b622779a.PNG)

Change V's color to yellow and find V's neighbours who are also in yellow.

![2](https://user-images.githubusercontent.com/10542217/69939453-c0c3e380-1494-11ea-90b0-bd86e7370bfb.png)

Connect V and w's neighbours, remove w from the graph.

![3](https://user-images.githubusercontent.com/10542217/69939454-c0c3e380-1494-11ea-97ac-c55b4008d234.png)

### How to select a vertex and a color

Greedy Algorithm: if to change a vertex V to a new color C can remove more vertices from the graph than other selections, then we do the change.

However, the selection is not unique because some other candidate selections can remove a same amount of vertices.

### Branch cutting

Branch cutting can help the program to decide whether keep going or return to previous branch.

Cases:

* The number of color remaining - 1 > the number of steps left
  
  e.g. there are red, yellow and blue in the board, but we only have 1 step left.

* If there exists a vertex V, such that the distance from V to V's farthest vertex is greater than the number of steps left, then no need to go further.

