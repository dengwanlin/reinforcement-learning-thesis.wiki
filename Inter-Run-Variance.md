Variance Between Different Runs# 

(Variance across seeds)

🔍 What We Measure## 

Given K runs under the same hyperparameters:

Variance of max reward

Variance of final reward

Variance of convergence episode

Variance of reward curve (per episode)

📊 Why It Matters## 

High inter-run variance → unstable training
→ bad hyperparameter choice

Some RL algorithms (e.g., PPO) are very sensitive to seeds.

📈 Plots## 

Error bands across seeds

Boxplots

Standard deviation curves