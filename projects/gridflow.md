# gridflow

## Summary
ML traffic-signal optimization for NYC's Midtown East corridor: a PPO reinforcement-learning agent benchmarked against classical signal control in a SUMO simulation.

## What it does
- Trains a PPO RL agent to control traffic signals in a SUMO simulation of a real NYC corridor (Midtown East, Manhattan).
- Benchmarks the trained agent against two classical, non-ML signal-control methods (fixed-time and actuated).
- Ships a 3D dashboard (React + react-three-fiber) that replays recorded runs or streams a live training session in real time, with reward and waiting-time charts.

## How it's built
- **Simulation & RL:** Python, SUMO, `gymnasium`, `stable-baselines3`/`sb3-contrib` for PPO, with curriculum learning and action masking to fix an aliasing bug in the action space.
- **Backend:** FastAPI + `uvicorn`/`websockets` streaming live training state to the frontend.
- **Frontend:** React with `react-three-fiber`/`three.js` for the 3D replay and live-training dashboard.
- **Benchmark harness:** records and compares controllers (fixed-time, actuated, RL) on consistent metrics (travel time, waiting time, throughput) across multiple demand profiles.

## What I learned
- Reported the headline result honestly even though it wasn't the one anyone sets out to get: SUMO's built-in actuated controller beat the trained RL agent on every metric tried.
- An action-aliasing bug in the RL action space needed masking to fix, not just more training.
- A 3-seed confirmation run showed an earlier curriculum-learning win on one demand profile didn't replicate.

## Status
Shipped as a portfolio/consulting-demo project.

## Links
- Repo: https://github.com/lindholmz27/gridflow
