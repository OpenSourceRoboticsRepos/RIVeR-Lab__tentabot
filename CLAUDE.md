# CLAUDE.md

Tentabot: reactive robot navigation that scores pre-sampled trajectories ("tentacles") on a local occupancy map.
Tentabot-Heuristic picks the best tentacle with a hand-made cost; Tentabot-DRL (IROS 2022, arXiv 2208.08034)
gives the occupancy values of the tentacles to a PPO policy. ROS 1 Noetic catkin package, Gazebo 11.

## Architecture

- `src/map_utility*.cpp`: `map_utility_server`, builds a local octomap from the laser scan and the depth point cloud.
- `src/tentabot*.cpp`, `src/trajectory_sampling_utility.cpp`, `src/goal_utility.cpp`: `tentabot_server`. With
  `drl_service_flag: false` a timer drives the robot (heuristic planner); with `true` it only offers the services
  `rl_step` (occupancy value of each of the 105 trajectories) and `update_goal`.
- `scripts/tentabot_drl/`: PPO training and testing with Stable-Baselines3; `tentabot_drl_config.py` reads the
  parameters (training mode) or the stored `training_log.csv` (testing mode).
- The Gym environment is in another repository, RIVeR-Lab/openai_ros
  (`task_envs/turtlebot3/turtlebot3_tentabot_drl.py`): start poses, goals, observations, collision rule, reward.
- `launch/tentabot_framework.launch` starts everything (with gzclient and RViz); `config/` has the settings per robot.
- `worlds/validation.world` holds the five test maps of the paper: `validation_overtaking` (M1),
  `validation_passing` (M2), `validation_crossing` (M3), `museum_static` (M4), `museum_static_and_dynamic` (M5).
- `dataset/benchmark/2022_IROS/training_data/IROS22_<method>/`: training logs; the last folder of each method has
  `trained_model.zip` (Stable-Baselines3 1.4.0, PyTorch 1.9.0, Gym 0.19.0).

## Build and run

Upstream: clone the dependencies of `docs/MANUAL_INSTALLATION.md` into a catkin workspace, `catkin build`,
`roslaunch tentabot tentabot_framework.launch`.

## Docker

`docker/Dockerfile` is upstream's (needs two zip files that are not in the repository). The replication uses:

- `docker/Dockerfile.demo` (+ `.dockerignore`), `docker/fetch_deps.sh`: image with pinned dependencies, CPU only.
- `docker/demo/run_demo.sh`: loops over `MAPS` and `METHODS`, `EPISODES` each, headless under Xvfb.
- `docker/demo/tentabot_headless.launch`: upstream nodes and configuration without GUI.
- `docker/demo/run_policy.py`: runs the upstream testing script unchanged and records the time of each step.
- `docker/demo/planner_episodes.py`: repeats the task with the heuristic planner (or TEB).
- `docker/demo/evaluate.py`: table against Fig. 7 of the paper, prints `[demo] RESULT: PASS|FAIL`.

    docker build -f docker/Dockerfile.demo -t tentabot:demo .
    docker run --rm --cpus=2 --memory=24g tentabot:demo
