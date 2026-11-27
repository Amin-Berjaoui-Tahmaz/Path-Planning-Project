# Path planning for a mobile robot with a 2-link arm (Informed-RRT*)

![Informed-RRT* growing a tree, smoothing the path and the robot tracking it](images/informed_rrt_star.gif)

*Random start and goal in a hospital-style floor plan. Blue/yellow: the RRT* tree. Green: smoothed base path. Red: path of the arm's end point.*

TU Delft course project (Planning & Decision Making). The robot is a differential-drive base with a 2-link arm on top, so a collision check has to cover the arm as well as the base.

## How it works

1. **RRT until a first path is found**, then **Informed-RRT\*** for 500 more nodes. New samples are only drawn inside the ellipse that could still improve the current best path, and nearby edges are rewired.
2. **Configuration space** is 4D: base x, y and the two arm joint angles. Obstacles are grown by the base radius, and each edge is checked for both the base and the arm links (`geometry.py`).
3. **Shortest path** through the tree with Dijkstra (`graph_search.py`).
4. **Smoothing:** the waypoints are fitted with splines so the base gets a path it can actually drive (`traj_smooth.py`).
5. **Tracking:** PID controllers on the base's linear and angular velocity, converted to left/right wheel speeds, plus a separate PID for the arm joints (`roomba.py`).

## Run it

```bash
pip install pygame numpy scipy
cd code
python main.py
```

The goal is random on every run. Close the window to stop.
