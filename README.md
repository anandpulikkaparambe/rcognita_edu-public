# Controller comparison for a 3-wheeled mobile robot (rcognita)

Course project: steering a non-holonomic 3-wheeled robot to a target pose and comparing control strategies in simulation, using the open-source **[rcognita](https://github.com/AIDynamicAction/rcognita)** framework for reinforcement learning and optimal control.

## What was compared
- **Nominal** (kinematic) controller
- **N_CTRL** controller
- **LQR** (linear-quadratic regulator)
- **MPC** (model predictive control)

All runs start from the same initial heading (1.57 rad) and seed, so the trajectories and costs can be compared directly.

## Results
| Nominal | LQR | MPC |
|---|---|---|
| ![Nominal](media/Nominal.svg) | ![LQR](media/lqr.svg) | ![MPC](media/MPC.svg) |

## Tech
Python · NumPy · SciPy · Matplotlib · rcognita · optimal control (LQR, MPC)

*The rcognita framework itself is not my work; this project covers the controller experiments run with it.*

---

> **Code:** the source code is kept in a private repository. It is available on request for interviews and technical discussions.
