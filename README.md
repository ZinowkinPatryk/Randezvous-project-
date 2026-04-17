# Rendezvous Problem Simulation

This project is a C++ and SFML-based simulation exploring the "rendezvous" problem for a group of agents. 
The environment is represented as a graph where an even number of agents navigate through vertices with the primary goal of pairing up.

##  Key Features & Mechanics

* **Graph Environment:** The simulation runs on a graph where coordinates and
* connections are loaded from an external `GrafStandartVer.txt` file.
* **Agent Algorithms:**
  * **DFS Agents (Red):** These agents explore the graph using the Depth-First Search algorithm,
    utilizing a built-in stack and tracking visited nodes.
  * **Random Agents (Blue):** These agents move randomly, prioritizing unvisited neighboring vertices first.
* **Pairing System:** Agents actively seek each other (`AgnetStatus::SEEKING`).
  When they land on the same vertex or adjacent fields, they communicate to pair up.
  Once paired, they turn green (`AgnetStatus::PAIRED`).
* **Bottlenecks:** The maximum capacity of a vertex is 2 agents. Once a pair is successfully formed,
   the vertex becomes blocked, which can create bottlenecks and trap other agents moving through the graph.

##  Controls
The simulation is step-based, allowing you to carefully observe the agents' behavior and movement logic.
* **Spacebar** - Execute the next movement step for all seeking agents and check for potential pairs.
* **R** - Hard Reset. Unblocks all vertices and returns all agents to their original starting positions to restart the simulation.
##  Research Goals
This simulation was designed to analyze specific behaviors in network traffic and multi-agent systems:
* To investigate how different search algorithms (DFS vs. Random) affect the average time it takes for a specific agent to find a partner.
* To measure how frequently paired agents cause traffic jams by blocking critical bottleneck vertices.
##  Requirements & Installation
To build and run this project, you will need:
* A **C++ Compiler** supporting C++17 or newer.
* **SFML Library** (Simple and Fast Multimedia Library) installed and linked to your project.
**Important:** Ensure that the `GrafStandartVer.txt` file is located in the root working directory when running the executable, otherwise, the graph map will not load.
## 📁 Project File Structure
* `main.cpp` - The main application loop, SFML window initialization, pairing logic, and event handling.
* `Agent.h` / `funckje_agent.cpp` - Definitions for the base `Agent` class and its derived classes (`Agent_dfs`, `Agent_random`), including their specific movement algorithms.
* `Wierzcholek.h` / `funckje.cpp` - Contains the `Vertex_` class and the logic for generating the map and loading data from the text file.
