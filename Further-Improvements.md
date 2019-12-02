In current version. the main idea to solve a puzzle is using Depth-first search (DFS) and heuristic algorithms. However, there are too many possibilities to move from one state to another state.

Therefore, 2 problems need to be considered at each state:
* Which color block should be selected.
* Which color should be set to the selected color block.

## Penalty
The penalties of making a wrong decision are such painful. If the program falls into a bad path at an early point, then it will try all the sub paths. This means the program will waste a lot of time on these bad paths.

![diagram](https://user-images.githubusercontent.com/10542217/69930787-a2042380-1479-11ea-9fb9-0ee0fa228128.png)

However, the program does not know if a path is good or bad until it tries the path.

Note: Branch cutting sometimes can help the program to jump out from a bad path, but not at the early point.

## Improvement
### A*

```
Maintain a priority queue => PQ
while PQ is not empty:
  For all states in PQ, select a state S which is the "closest" to the goal.
  if S is the goal, then done.
  else:
    Get all child states from S => S_children
    Put S_children in PQ
```

Now the problem is how to measure the "distance" from a state to the goal?

* The number of colors remaining.
* The number of color blocks remaining.
* The number of steps remaining.

However, what is the priority of these three bullets?

For example:

![puzzle#1](https://user-images.githubusercontent.com/10542217/69931945-0aed9a80-147e-11ea-9613-9614aee20268.JPG)

The puzzle#1 above has 2 colors and 9 color blocks. The puzzle#1 can be solved in 2 steps.

![puzzle#2](https://user-images.githubusercontent.com/10542217/69931963-1b9e1080-147e-11ea-9570-a420417c6192.JPG)

The puzzle#2 above has 3 colors and 6 color blocks. The puzzle#2 can be solved in 3 steps.

We can see the puzzle#1 has 3 more color blocks and 1 less color than puzzle#2, but puzzle#1 only needs 2 steps.

Note: This is just a very simple example, we cannot say "less colors remaining" is always better than "less color blocks remaining", and a counterexample can be easily found.


### Longest Path

```
while(current state is not goal):
  Find the longest path => P    // there can be not only one longest path
  Select a vertex on path P and change its color to shrink the P 
```

In natural language, the program keep reducing the length of the longest path.

However:

* To find the longest path is NP-Complete. Refer: [https://en.wikipedia.org/wiki/Longest_path_problem](https://en.wikipedia.org/wiki/Longest_path_problem)

* Each state can have a different longest path.

* A state can have more than one longest path. In other words, the longest paths have same length.

* Which vertex should be selected to reduce the length of the longest path?