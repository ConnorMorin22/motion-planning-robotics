# Motion Planning & Control for Robotics 🤖

This project focuses on **robotic navigation and motion planning**, implementing **A\*** search and **trajectory generation** algorithms in **C++ and Python**.  
It demonstrates how autonomous systems plan safe, efficient paths while adapting to changing environments and control constraints.

---

## 🧠 Overview

- **Goal:** Develop algorithms that plan and execute optimal paths for a robot navigating through a simulated environment.  
- **Tech stack:** C++, Python, Eigen, ROS.  
- **Core concepts:** Path planning, heuristic search (A*), trajectory smoothing, PID control.

---

## ⚙️ Current Progress

- [x] A* grid-based pathfinding implementation  
- [x] Cost function optimization for shortest path  
- [ ] Trajectory smoothing and velocity profiling  
- [ ] PID controller for motion control  
- [ ] Dynamic obstacle avoidance simulation  

---

## 📦 Installation

```bash
git clone https://github.com/ConnorMorin22/motion-planning-robotics.git
cd motion-planning-robotics
mkdir build && cd build
cmake ..
make
