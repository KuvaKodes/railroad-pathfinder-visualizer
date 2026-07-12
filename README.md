# Railroad Pathfinder Visualizer

A pathfinding visualizer built on a real US/Canada/Mexico railroad network. It loads
~21,800 rail nodes and ~25,000 rail edges from real-world rail network data, builds a
weighted graph (edge weights are great-circle distances computed with the law-of-cosines
haversine-style formula), and finds routes between named cities using both **Dijkstra's
algorithm** and **A\*** search (using great-circle distance to the destination as the
heuristic). The entire search runs inside a live **Tkinter** GUI: as each algorithm
explores the graph, every edge it visits is drawn and turned red in real time, and once
the destination is reached the final shortest path is highlighted in blue.

Two windows are opened back-to-back for a given start/end city pair — the first runs
Dijkstra, the second runs A* — so you can visually compare how much of the graph each
algorithm explores before finding the optimal route.

## What it does

- Parses `rrNodes.txt` (node ID → latitude/longitude), `rrEdges.txt` (node ID pairs
  defining rail segments), and `rrNodeCity.txt` (maps ~49 major North American cities to
  their nearest rail node) into an in-memory weighted graph.
- Computes edge weights as great-circle distances (in miles) between connected nodes
  using the law-of-cosines approximation:
  `acos(sin(y1)*sin(y2) + cos(y1)*cos(y2)*cos(x2-x1)) * R`.
- Runs **Dijkstra's algorithm** (uniform-cost search via a priority queue / heap) from a
  start city's rail node to an end city's rail node.
- Runs **A\* search**, using the same great-circle distance formula as an admissible
  heuristic to the goal node, to find the same shortest path while typically expanding
  fewer nodes.
- Renders the full rail network on an 800x800 Tkinter canvas, projecting lat/long to
  pixel coordinates, and animates the search: explored edges turn **red**, and the final
  path from start to end turns **blue**.
- Prints total path distance (in miles) and, in commented-out code at the bottom of the
  main script, supports timing comparisons between the two algorithms.

## How to run

Requires Python 3 with Tkinter available (Tkinter ships with most standard CPython
installs; on some Linux distros you may need to install a `python3-tk` package
separately).

From this directory, run the main script with a start city and an end city as
command-line arguments (both must be full city names from `rrNodeCity.txt`, e.g.
`Phoenix`, `Atlanta`, `Washington DC`, `Ciudad Juarez`):

```bash
python3 "2 Vardhan Kushaan train_routes.py" Phoenix Atlanta
```

This will:
1. Load and preprocess the rail graph (prints time taken to build the weighted graph).
2. Open a Tkinter window animating Dijkstra's search from Phoenix to Atlanta, print the
   total distance, then wait in its own event loop.
3. Close that window to open a second Tkinter window animating A* search for the same
   route.

City names with spaces (like `Washington DC` or `Ciudad Juarez`) should be passed as a
single quoted argument, e.g.:

```bash
python3 "2 Vardhan Kushaan train_routes.py" "Washington DC" "St Louis"
```

## Data

- `rrNodes.txt` — ~21,800 rail network nodes, each with a numeric ID and lat/long
  coordinates.
- `rrEdges.txt` — ~25,000 undirected edges connecting node IDs, representing rail
  segments.
- `rrNodeCity.txt` — maps ~49 major North American cities to their nearest rail node ID.
- `north_america_boundaries.txt` — supplementary North America boundary coordinate data
  included alongside the rail data set (not currently read by the main script).

This data models a real North American rail network and was provided as part of the
course assignment this project was built for.

## Tech stack

- Python 3
- Tkinter (GUI / canvas rendering and live animation)
- Core algorithms implemented from scratch: Dijkstra's algorithm and A* search, both
  using Python's `heapq` for the priority queue/fringe
- Great-circle distance (law of cosines) for edge weights and the A* heuristic

## Context

This was built as the final project for a TJHSST AI course (AI 1/2), Unit 4. It was a
paired project (see the main script's filename).

`distanceDemo.py` and `tkinterDemo.py` in this repo are **teacher-provided starter/demo
snippets**, not original work — `tkinterDemo.py` is explicitly attributed "By Tarushii
Goel" in its own comments, and `distanceDemo.py` is the same great-circle-distance demo
function used as the starting point for the `calcd` function in the main project script.
They're kept here because the main script builds directly on the ideas they demonstrate,
but they should not be read as part of the original project work — only the main script
(`2 Vardhan Kushaan train_routes.py`) is the actual project deliverable.
