CartPole-v1

A classic control benchmarking task where an agent must balance a pole on a moving cart.

🎯 Task Description

The agent applies forces to the left or right in order to keep the pole upright as long as possible.

📊 State Space (4D continuous)

Cart position

Cart velocity

Pole angle

Pole angular velocity

🎮 Action Space (Discrete)

0 – Push cart left

1 – Push cart right

🏆 Reward Structure

+1 for every timestep the pole is balanced

Maximum episode length: 500 steps

⛔ Termination Conditions

Pole angle exceeds ±12°

Cart position exceeds track limits

Episode reaches time limit

🔍 Why It Matters for Hyperparameter Analysis

Extremely fast learning → good for convergence metrics

Sensitive to:

learning rate

entropy coefficient

exploration schedule (for DQN)

Low variance across seeds → good baseline