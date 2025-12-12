# drone_path_planning_ai
This project implements an autonomous drone navigation simulator capable of planning optimal paths in a dynamic 2D grid environment. The drone learns to reach a target location while avoiding static and dynamic obstacles using Reinforcement Learning (Q-Learning &amp; DQN). A classical A* algorithm is also implemented for comparison.

The simulator provides:
Real-time visualization
Training analytics
A* vs RL performance comparison
Adaptive navigation behavior

🎯 Key Features
✨ RL-based navigation (Q-Learning + Deep Q-Network)
✨ A* pathfinding baseline
✨ Dynamic & static obstacles
✨ Custom environment generator
✨ Real-time simulation using Pygame
✨ Reward shaping & Q-table updates
✨ Neural network policy training
✨ Performance graphs & heatmaps
✨ Modular, scalable codebase

🧠 Algorithms Implemented
1. Q-Learning
Tabular RL for discrete state-action mapping
Epsilon-greedy exploration
Fast, stable learning in small grids
2. Deep Q-Network (DQN)
Neural network–based RL for larger grids
Experience Replay Buffer
Target Network for stable training
3. A* Search Algorithm
Classic heuristic shortest-path algorithm
Provides baseline for comparison

🧩 Project Architecture
environment/        → Grid, obstacles, rewards, state encoder  
agent/              → Q-learning & DQN agent implementations  
algorithms/         → A* and Dijkstra path planners  
simulator/          → Training loops, visualization engine  
analytics/          → Plots, heatmaps, comparison tools  
config/             → Hyperparameters & environment configs  
data/               → Logs, saved models, results  
docs/               → Diagrams & documentation  
main.py             → Run the full simulation  
train_q_learning.py → Train using Q-learning  
train_dqn.py        → Train using DQN  
run_a_star.py       → Compute A* baseline path  

🛠 Tech Stack
Python 3.x
NumPy
Pygame / Tkinter
Matplotlib
TensorFlow / PyTorch (for DQN)
OpenAI Gym–style environment (custom)

🚀 How It Works
1. Environment
A 2D grid world
Static & dynamic obstacles
Start and goal placement
Reward & state generation
2. Agent
Chooses actions (Up/Down/Left/Right)
Receives rewards
Updates Q-table or trains neural network
3. Training Loop
Reset environment
Agent explores & exploits
Learns from reward signals
Measures performance
4. A* Baseline
Computes shortest path
Used for direct comparison

📈 Visualizations
The simulator provides:
Grid animation of drone movement
A* path overlay
RL policy heatmaps
Training reward curves
Success rate curves
Comparison charts: A* vs RL
