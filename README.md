# PATHFINDER.ai

### AI Search Algorithm Visualizer

An interactive browser-based visualization tool for learning and comparing **AI search algorithms** on a grid-based pathfinding problem.

PATHFINDER.ai provides animated visualizations of uninformed, informed, bidirectional, and local search algorithms while connecting them to core **Artificial Intelligence concepts such as problem formulation, search strategies, heuristics, and agent types**.


##  Features

* Interactive grid-based pathfinding visualization
* Seven search algorithms:

  * Breadth-First Search (BFS)
  * Depth-First Search (DFS)
  * Uniform Cost Search (UCS)
  * Greedy Best-First Search
  * A* Search
  * Bidirectional BFS
  * Hill Climbing
* Animated search exploration
* Animated path reconstruction
* Interactive start/end node placement
* Wall drawing and erasing
* Random maze generation
* Adjustable animation speed
* Adjustable grid size
* Search statistics
* Algorithm complexity information
* Algorithm property comparison
* AI unit mapping
* Agent-type explanations
* Mouse and touch support
* Responsive canvas resizing
* Dark-themed developer-style interface


##  Algorithms

| Algorithm             | Type                    | Optimal | Heuristic | Complexity     |
| --------------------- | ----------------------- | ------: | --------: | -------------- |
| **BFS**               | Uninformed Search       |       ✓ |         ✗ | `O(V + E)`     |
| **DFS**               | Uninformed Search       |       ✗ |         ✗ | `O(V + E)`     |
| **UCS**               | Uniform Cost Search     |       ✓ |         ✗ | `O(b^(1+C/ε))` |
| **Greedy Best-First** | Informed Search         |       ✗ |         ✓ | `O(b^m)`       |
| **A***                | Optimal Informed Search |       ✓ |         ✓ | `O(b^d)`       |
| **Bidirectional BFS** | Bidirectional Search    |       ✓ |         ✗ | `O(b^(d/2))`   |
| **Hill Climbing**     | Local Search            |       ✗ |         ✓ | `O(∞)`         |

> Complexity values shown above are the values presented by the application's built-in algorithm information panel.


##  AI Unit Mapping

The visualizer connects the pathfinding problem to three AI learning units.

### Unit 1 — Problem Formulation

The grid is modeled as a search problem:

* **State:** `(row, column)` position on the grid
* **Initial State:** Start cell
* **Goal State:** End cell
* **Operators:** Move up, down, left, or right
* **Step Cost:** `1` per movement

### Unit 2 — Search Algorithms

The application demonstrates:

* Breadth-First Search
* Depth-First Search
* Uniform Cost Search
* Greedy Best-First Search

### Unit 3 — Informed and Advanced Search

The application demonstrates:

* A* Search
* Bidirectional BFS
* Hill Climbing


##  Agent Types

The application also demonstrates different AI agent concepts.

| Algorithm         | Agent Type          |
| ----------------- | ------------------- |
| BFS               | Goal-Based Agent    |
| DFS               | Goal-Based Agent    |
| UCS               | Utility-Based Agent |
| Greedy Best-First | Goal-Based Agent    |
| A*                | Utility-Based Agent |
| Bidirectional BFS | Goal-Based Agent    |
| Hill Climbing     | Reflex Agent        |


##  How to Use

### 1. Open the Application

The project is a standalone HTML application, so no backend server or build process is required.

Open the HTML file directly in a modern web browser.

### 2. Select an Algorithm

Choose an algorithm from the **Algorithm** panel.

The right-hand information panel updates automatically with:

* Algorithm description
* Time complexity
* Space complexity
* Completeness
* Optimality
* Heuristic usage
* Agent type

### 3. Set Start and End Nodes

Use the drawing tools:

* **Start** — place the starting node
* **End** — place the goal node
* **Wall** — draw obstacles
* **Erase** — remove cells or nodes

The default grid starts with a start node and end node already placed.

### 4. Draw Obstacles

Select **Wall** and drag across the grid to create obstacles.

The search algorithms must navigate around these obstacles.

### 5. Run the Algorithm

Press **RUN** to start the selected search algorithm.

The visualization shows the algorithm's exploration process and then animates the discovered path.

### 6. Experiment

Try the same maze with different algorithms to compare:

* Number of visited cells
* Path length
* Execution time
* Search behavior
* Heuristic usage
* Optimality



##  Controls

| Control           | Description                                      |
| ----------------- | ------------------------------------------------ |
| **Speed**         | Controls animation delay between search steps    |
| **Grid Size**     | Changes the number of columns and rows           |
| **RUN**           | Executes the selected algorithm                  |
| **Clear Path**    | Removes search results while preserving the grid |
| **Clear All**     | Resets the entire grid                           |
| **Generate Maze** | Creates a randomized obstacle layout             |


##  Statistics

After an algorithm finishes, the statistics panel displays:

* **Visited** — number of exploration steps
* **Path Length** — number of cells in the resulting path
* **Time** — algorithm execution time measured using `performance.now()`
* **Status** — current search result

Possible statuses include:

* `Ready`
* `Running…`
* `Found!`
* `No Path`

##  Visualization Legend

| Visual State      | Meaning                                 |
| 🟢 Start Node     | Initial state                           |
| 🟠 End Node       | Goal state                              |
| ⬛ Wall            | Obstacle                                |
| 🟩 Visited        | Explored state                          |
| 🔵 Frontier       | Search frontier                         |
| 🟣 Path Found     | Final path                              |
| 🟡 Bi-Dir Overlap | Meeting point of bidirectional searches |



## 🧩 Technical Overview

The project is implemented as a self-contained web application using:

* **HTML5** — application structure
* **CSS3** — layout, styling, animations, and responsive UI
* **JavaScript** — grid management, search algorithms, animation, and interaction
* **HTML Canvas** — pathfinding grid rendering

No external JavaScript frameworks or backend services are required.

The interface uses:

* `JetBrains Mono`
* `Syne`

for its typography.



##  Project Structure

A minimal version of the project can consist of:

```text
PATHFINDER.ai/
└── index.html


The current implementation contains the HTML, CSS, and JavaScript in a single HTML file.



##  Algorithm Details

### Breadth-First Search

BFS explores the grid level by level using a queue.

Because every movement has equal cost, BFS guarantees a shortest path when a path exists.

### Depth-First Search

DFS explores one branch as deeply as possible before backtracking.

It can find a path quickly in some cases, but the resulting path is not guaranteed to be the shortest.

### Uniform Cost Search

UCS expands the state with the lowest accumulated path cost.

Since every grid movement currently has a cost of `1`, UCS behaves similarly to BFS for this application.

### Greedy Best-First Search

Greedy search prioritizes states based on their estimated distance to the goal.

The application uses **Manhattan distance** as its heuristic:

```text
h(n) = |rowₙ - rowgoal| + |colₙ - colgoal|
```

### A* Search

A* combines the cost already traveled with the heuristic estimate:

```text
f(n) = g(n) + h(n)
```

where:

* `g(n)` = cost from the start to the current state
* `h(n)` = estimated cost from the current state to the goal

The implementation uses Manhattan distance as its heuristic.

### Bidirectional BFS

Bidirectional BFS searches simultaneously from:

* the start node
* the goal node

The searches attempt to meet in the middle, potentially reducing the amount of exploration required.

### Hill Climbing

Hill Climbing is a local-search strategy.

At each step, it chooses a neighboring state with a better heuristic value. It can become stuck at a local optimum because it does not perform a complete global search.

The implementation includes a limited randomized restart behavior when progress stalls.

---

## 🧱 Maze Generation

The **Generate Maze** feature creates an obstacle-filled grid using randomized walls and recursive subdivision.

The generated maze:

1. Clears the existing grid
2. Creates boundary walls
3. Adds randomized internal walls
4. Applies recursive subdivision
5. Places the start node near the top-left
6. Places the end node near the bottom-right
7. Clears space around the endpoints

After generation, select an algorithm and press **RUN**.


##  Input Support

The grid supports:

* Mouse click
* Mouse drag
* Touch interaction

This allows walls and nodes to be placed on both desktop and touch-enabled devices.


##  Requirements

A modern web browser with support for:

* HTML5
* CSS3
* JavaScript ES6+
* Canvas API

Recommended browsers include recent versions of:

* Chrome
* Edge
* Firefox
* Safari



##  Running Locally

No installation is required.

1. Download or clone the project.
2. Open the HTML file in a browser.
3. Place start/end nodes and walls.
4. Select an algorithm.
5. Press **RUN**.

For example:

```bash
git clone <your-repository-url>
cd PATHFINDER.ai
```

Then open the HTML file in your browser.


## 🎓 Educational Purpose

PATHFINDER.ai is designed primarily as an **educational visualization tool**.

It can be used to understand:

* State-space representation
* Initial and goal states
* Operators and transition models
* Search trees
* Frontier expansion
* Heuristic search
* Optimality
* Completeness
* Local search
* Agent architectures
* Algorithm complexity

It is especially useful for visually comparing how different AI search strategies behave on the same problem.



## ⚠️ Implementation Notes

The current application uses an unweighted four-directional grid:

```text
↑
←  → 
↓
```

Every movement has a cost of `1`.

Consequently, algorithms such as BFS and UCS produce equivalent shortest-path behavior under the current cost model.

The application is intended for visualization and learning rather than production-grade pathfinding.



##  Possible Future Improvements

Potential extensions include:

* Weighted terrain
* Diagonal movement
* Adjustable heuristic functions
* Dijkstra's algorithm
* IDDFS
* Beam Search
* Bidirectional A*
* Jump Point Search
* Algorithm benchmarking
* Step-by-step execution controls
* Pause/resume functionality
* Search tree visualization
* Export/import maze layouts
* Keyboard controls
* Persistent maze configurations
* More detailed performance metrics




##  Project

**PATHFINDER.ai — AI Search Algorithm Visualizer**

An interactive demonstration of AI search and pathfinding concepts implemented entirely in the browser.
