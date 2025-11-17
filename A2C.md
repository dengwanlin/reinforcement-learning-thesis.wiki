Advantage Actor-Critic (A2C)

Advantage Actor-Critic (A2C) is the synchronous, deterministic version of A3C.
It is simpler than PPO but introduces more variance in gradient estimates.

This makes A2C an ideal algorithm for studying instability and variance metrics.

🧩 Algorithm Summary

A2C consists of:

Actor: updates policy parameters using the advantage

Critic: learns a value function baseline

Synchronous updates from multiple parallel workers

Unlike PPO, A2C does not have clipping or trust region constraints → updates can be unstable.

🔢 Loss Function
<br>
<img width="590" height="180" alt="image" src="https://github.com/user-attachments/assets/36309677-4401-45f5-99d6-8774a00c87dc" />

⚙️ Key Hyperparameters
1. Learning Rate

Most important hyperparameter in A2C.

Too high → immediate divergence

Too low → extremely slow learning

A2C tends to be more sensitive than PPO.

2. Entropy Coefficient

Critical for A2C stability.

High entropy → encourages exploration, increases variance

Low entropy → faster convergence, risk of low-quality local optimum

Strong interaction with learning rate

Often shows big effects in:

Intra-run variance

Final policy stability

3. Value Loss Coefficient

Controls how strongly critic affects learning.

Low → unstable value estimates

High → policy updates get overshadowed

4. Discount Factor (γ)

Typical values 0.95–0.99.

5. GAE Lambda (λ)

Used in some A2C implementations.

Lower λ → high variance

Higher λ → smooth but slower advantage estimation

🚨 Known Instabilities

A2C is sensitive to:

noisy gradients

misaligned value function

large learning rates

high-variance rewards (Hopper especially)

Consequences:

reward oscillation

slow/late convergence

high inter-run variance

frequent collapse in continuous environments

🔍 Best Metrics for Evaluating A2C

A2C is excellent for analyzing:

Intra-run variance

Inter-run variance

Convergence noise

Entropy effects

Final policy reward distribution

These align directly with your research questions.

🎯 Why A2C Is Valuable for Hyperparameter Studies

A2C is a powerful "stress test" algorithm for your metrics:

sensitive to most hyperparameters

shows high variance → ideal for variance analysis

discrete and continuous environments behave differently

useful contrast to PPO

Using both PPO & A2C allows your study to generalize across algorithms with different stability characteristics.