LunarLander-v3 (Discrete)

A lunar lander must use discrete thrusters to safely land on a designated landing pad.

🎯 Task Description

Control the lander by firing:

left orientation engine

right orientation engine

main engine

do nothing

To make a soft landing.

📊 State Space (8D continuous)

x position

y position

x velocity

y velocity

angle

angular velocity

left leg ground contact (binary)

right leg ground contact (binary)

🎮 Action Space (Discrete)

0 – Do nothing

1 – Fire left orientation engine

2 – Fire main engine

3 – Fire right orientation engine

🏆 Reward Structure

+100 to +140 for landing successfully

-100 for crashing

-0.03 × fuel used

+10 for each leg contacting the ground

🔍 Why It Matters for Hyperparameter Analysis

High sensitivity to learning rate

Reward shaping affects variance

Known instability with too-high LR in PPO

Good for:

inter-run variance

collapse after peak reward

convergence delays