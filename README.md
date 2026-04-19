# Treasure Hunt Game - Project README
### Richard Hawkins

## Project Overview
This project involves developing an intelligent agent (a pirate) capable of navigating a maze to find a treasure. The solution leverages Deep Q-Learning, a form of Reinforcement Learning, to train the agent to find the optimal path through the environment while maximizing rewards and avoiding obstacles.

## Work Summary
### Starter Code Provided
The following components were provided as the foundation for the project:
*   **`TreasureMaze.py`**: A Python class representing the environment. It defines the maze structure, handles state transitions, validates move logic, and calculates rewards based on the agent's actions (e.g., reaching the treasure, hitting a wall, or revisiting a cell).
*   **`GameExperience.py`**: A Python class that manages "Experience Replay." It stores the outcomes of previous episodes (states, actions, rewards) so the agent can learn from past explorations rather than just the most recent step.
*   **Notebook Skeleton**: A Jupyter notebook containing imports, environment visualization tools, the neural network model architecture (`build_model`), and a skeleton for the main training loop (`qtrain`).

### Code Created
My primary contribution was the implementation of the Deep Q-Learning algorithm within the `qtrain` function. Key logic I created include:
*   **Starting State Logic**: Implementing random starting positions for the pirate to ensure the model generalizes across the entire maze.
*   **Epsilon-Greedy Strategy**: Developing the logic to balance exploration (predicting random actions to discover new paths) and exploitation (using the model's current knowledge to take the best action).
*   **Experience Integration**: Wiring the agent’s actions to the `GameExperience` object and utilizing the stored data to train the Keras-based neural network.
*   **Training Loop Control**: Implementing logic to monitor win rates and verify the agent's performance using a completion check before concluding the training process.

### What do computer scientists do and why does it matter?
Computer scientists design and build software systems to solve complex problems and automate tasks that would be difficult or impossible for humans to handle manually. In the context of Artificial Intelligence, computer scientists create systems that can learn from data, allowing for autonomous decision-making. This matters because it drives innovation in critical fields ranging from logistics and pathfinding (as seen in this project) to medical diagnostics and environmental modeling making processes more efficient, accurate, and scalable.

### How do I approach a problem as a computer scientist?
Approaching a problem as a computer scientist involves a process of decomposition and iterative refinement. 
1.  **Abstraction**: I first define the environment (the maze), the agent (the pirate), and the goals (the treasure). 
2.  **Modularization**: I break the system into manageable parts, such as separating the environment logic from the learning algorithm. 
3.  **Iteration**: I train the model, analyze its failures (e.g., getting stuck in loops), and adjust hyperparameters like the learning rate or exploration decay. 
4.  **Verification**: Finally, I use rigorous testing (like the `completion_check`) to ensure the solution is robust and consistent across all possible scenarios.

Software developers and computer scientists hold a significant ethical burden. I am responsible for ensuring that the AI is safe and its behavior is predictable. This means creating systems that do not exhibit harmful biases or exploit loopholes that could lead to negative outcomes. Protecting user data and providing transparency into how a system makes decisions are also paramount. I must also ensure the software is reliable, maintainable, and fulfills the business requirements without introducing technical debt or security vulnerabilities. This involves documenting the code correctly and verifying that the AI achieves its goals efficiently, protecting the organization’s reputation and resources.
