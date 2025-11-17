Continuous-control version of Lunar Lander with smoother dynamics and harder optimization landscape.

🎯 Task Description

Use continuous-valued thrusters to land softly.

📊 State Space

Same 8D as LunarLander-v3.

🎮 Action Space (Continuous)

2-dimensional vector:

Main engine thrust (range: -1 to +1)

Side engine thrust (range: -1 to +1)

🏆 Reward Structure

Similar to discrete version, but fuel penalty depends on continuous thrust intensity.

🔍 Why It Matters for Hyperparameter Analysis

Requires stable continuous-policy learning

Much more sensitive to:

policy network size

learning rate

entropy coef

value/policy loss balance

Known instability for both PPO & A2C

This environment is excellent for testing:

intra-run variance

hyperparameter interactions

continuous-action exploration behavior