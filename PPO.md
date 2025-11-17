Proximal Policy Optimization (PPO)

Proximal Policy Optimization (PPO) is one of the most widely used on-policy reinforcement learning algorithms due to its balance between training stability and sample efficiency.

This page explains the algorithm, its hyperparameters, and why PPO is valuable for hyperparameter sensitivity analysis.

🧩 Algorithm Summary

PPO is an actor–critic method that performs multiple gradient updates while preventing the updated policy from deviating too far from the previous one.

Its core innovation is the clipped surrogate objective, designed to stabilize policy updates.

🔢 Objective Function

PPO maximizes:<br>
<img width="679" height="190" alt="image" src="https://github.com/user-attachments/assets/277f07c1-0854-42fe-ac39-bc11db746bee" /> 
<br>
⚙️ Key Hyperparameters

Below are the most important hyperparameters and how they affect performance (very relevant for your study):

1. Learning Rate

Too high → reward collapse

Too low → slow convergence

Often the most sensitive hyperparameter in PPO

Strong interaction with clip range and batch size

2. Clip Range (ε)

Lower → safer but slower

Higher → more aggressive, risk of divergence

Controls stability of updates

3. GAE Lambda (λ)

Generalized Advantage Estimation.

Higher (0.95–0.99) → smoother advantages

Lower → more variance but faster learning

4. Discount Factor (γ)

Higher → long-horizon learning

Lower → stable but myopic behavior

5. Entropy Coefficient

Controls exploration.

Large → more exploration, unstable reward

Small → prone to premature convergence

Strong effect on variance metrics

6. Value Loss Coefficient

Balances actor and critic losses.

Too low → poor value predictions

Too high → unstable policy update

7. Batch Size / Mini-batch Size / Epochs

Affects gradient variance and update smoothness.

Small batch → noisy updates

Many epochs → overfitting to recent data

📉 Known Instabilities

PPO is known to fail under:

High learning rate

Too many epochs per update

Too large advantage variance

Unstable reward signals (e.g., Hopper, LLContinuous)

These instabilities directly relate to your study on:

Convergence

Inter-run variance

Collapse after improvement

🔍 Best Metrics for Evaluating PPO

These metrics are particularly insightful:

Convergence curves

Max reward

Inter-run variance

Collapse detection

Final policy stability

🎯 Why PPO is Important for Hyperparameter Research

PPO is very sensitive to many hyperparameters simultaneously, making it ideal for:

studying hyperparameter interactions

analyzing reward collapse modes

evaluating variance between seeds

understanding continuous vs discrete action behavior
