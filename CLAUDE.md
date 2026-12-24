# CLAUDE.md

## What this is

VPMPCC (Li et al., "A Data-Driven Aggressive Autonomous Racing Framework Utilizing Local Trajectory Planning with
Velocity Prediction", ICRA 2025), now extended to EVO-MPCC. ROS 1 Noetic workspace with an F1TENTH simulator and a
model predictive contouring control (MPCC) planner written in Python with CasADi and IPOPT. The planner's cost adds a
term that keeps the planned speed near a reference velocity profile (RVP) stored with the track.

## Layout

- `src/evo-mpcc_planner/src/nonlinear_mpc_casadi/scripts/`: `Nonlinear_MPC.py` (model, cost, constraints, solver),
  `Nonlinear_MPC_node.py` (ROS node: track, 40 Hz control loop), `planner_loader.py` (entry point).
- `src/f1tenth_simulator/`: simulator (`node/simulator.cpp`, single-track model with Pacejka tyres in
  `src/std_kinematics.cpp`, 100 Hz, lidar-based collision check), `launch/pbl_sim.launch`, `pbl_params.yaml`.
- `params/ddrx_unified_params.yaml`: track, `home_dir`, `params_file`. `params/mpc/`: `BO_params_icra.json` is the
  ICRA 2025 paper (EVO-RVT form); `BO_params_LTM.json` and `BO_params_OT.json` belong to the later EVO-MPCC paper.
  The default is `BO_params_OT` (overtaking).
- `toolkit/`: CasADi 3.5.5 for Python 3.8, the map, and the track `wheV1racing` (reference line with the RVP as third
  column, derivatives, left and right boundaries).
- `build/`, `devel/`: tracked, from the authors' machine; paths are fixed to `/home/ddrx/f1tenth_ws`.

## Run (upstream)

`./toolkit/sim_setup.sh -n mapwheV1` (simulator and RViz), `roslaunch nonlinear_mpc_casadi ddrx_nmpcc.launch`
(planner), then a "2D Nav Goal" in RViz as the start signal. The Bayesian optimisation of the parameters is not in
the repository.

## Docker (replication)

- `Dockerfile`: `ros:noetic-robot-focal`, builds the workspace at `/home/ddrx/f1tenth_ws`. CPU only.
- `docker/run_demo.sh` starts `docker/demo/race.launch`: upstream simulator without RViz, upstream planner with
  `BO_params_icra`, and `lap_monitor.py`, which sends the start signal, times the laps and compares them with the paper.
- `docker/demo/timed_planner.py` runs the upstream node unchanged and records the time of each solve.
- `docker/demo/sim_clock.py`: optional simulated clock (`-e RTF=0.5`) to check that results do not depend on host speed.
- `docker/demo/make_variant.py`: comparison runs (`-e MODE=no_vp`, `-e MODE=mpcc`).

```bash
docker build -t osrr/zhouhengli__vpmpcc:demo .
docker run --rm --cpus=2 osrr/zhouhengli__vpmpcc:demo              # 1 + 25 laps, about 8 minutes
docker run --rm --cpus=2 -e LAPS=3 -e MODE=no_vp osrr/zhouhengli__vpmpcc:demo
```

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/zhouhengli__vpmpcc:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/zhouhengli__vpmpcc:demo osrr/zhouhengli__vpmpcc:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
