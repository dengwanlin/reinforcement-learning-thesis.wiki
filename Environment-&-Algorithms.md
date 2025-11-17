Environment & Algorithms Overview# 

This chapter documents all environments and algorithms used in this reinforcement learning hyperparameter-study project.

Each environment and algorithm has its own dedicated page, including:

* Task description

* State & action space

* Reward shaping

* Episode termination conditions

Why the environment matters for hyperparameter sensitivity

🌍 Environments## 

We evaluate four RL environments covering discrete control, continuous control, and MuJoCo physics:

[[CartPole-v1]] — Fast convergence, classic control

[[LunarLander-v3]] — Discrete control with shaped rewards

[[LunarLanderContinuous-v3]] — Continuous control version

[[Hopper-v4]] — MuJoCo biomechanical system, high sensitivity

🤖 Algorithms## 

We use three main reinforcement learning algorithms:

[[PPO]] — Stable on most environments

[[A2C]] — Efficient but high variance
Each algorithm page includes:
hyperparameters → expected effects → known instability patterns.

This section provides the foundation necessary to interpret the results and understand how hyperparameters interact with environment dynamics.