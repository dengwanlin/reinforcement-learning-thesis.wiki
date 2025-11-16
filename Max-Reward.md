Maximum Reward Analysis# 

This page describes how to evaluate and compare the maximum reward achieved by different hyperparameter configurations.

🔍 Definition## 

Max (eval) reward =
The highest evaluation reward obtained across all episodes of a run.

We only use evaluation episodes to avoid noise in training rewards.

📊 What We Measure## 

Max reward for each run

Average max reward across repeated runs

Distribution of max reward across seeds

Sensitivity of max reward to hyperparameters

🧪 Why It Matters## 

Max reward tells us:

The upper performance bound achievable

Whether hyperparameters limit the agent’s capability

Which configurations are worth further tuning

📈 Plots to Include## 

Boxplot of max reward across seeds

Max reward vs hyperparameter (learning rate, γ, batch size...)

Correlation matrix of hyperparameters vs max reward