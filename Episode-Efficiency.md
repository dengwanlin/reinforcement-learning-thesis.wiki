Episodes Needed to Reach Target Reward# 

This measures sample efficiency.

🔍 Definition## 

For a given threshold reward 𝑅𝑡𝑎𝑟𝑔𝑒𝑡:

Episode Efficiency = the first episode where reward ≥ R_target

If never reached → assign inf or a maximum cap.

📊 Why It Matters## 

Measures how fast the agent learns

Essential for comparing learning rates

Sensitive to exploration hyperparameters

📈 Plots## 

Episodes-to-target vs hyperparameters

Survival curve (fraction of runs reaching R_target over time)