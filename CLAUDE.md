# CLAUDE.md

## What this is

Branch `iros`: the code of "Space-Time Graphs of Convex Sets for Multi-Robot Motion Planning" (IROS 2025,
arXiv 2503.00583). Pure Python on top of Drake; CPU only. The default branch (`main`) is a rewrite in C++ for a later
paper (arXiv 2607.00444) with other instances and results.

A robot path is a shortest path in a graph of space-time convex sets (cost: travel time, limit: `vlimit` per axis).
Trajectories of other robots and of moving discs are cut out of the sets (ECD, squares of half-side = safe distance).

## Layout

- `mrmp/stgcs.py` - the graph (`STGCS.from_env`, `solve`); `mrmp/graph.py` - wrapper of Drake's
  `GraphOfConvexSets` (convex relaxation and random rounding); `mrmp/ecd.py` - `reserve`, exact convex decomposition.
- `mrmp/pbs.py` - Priority-Based Search and collision check; `baselines/rp_stgcs.py` - random (RP) and fixed (SP)
  priority orders; `baselines/st_rrt_star`, `baselines/tprm` - sampling-based baselines.
- `environment/` - maps, obstacles, generator of the instances; `demos/` - single cases with animation windows.
- `exp.py -problem_set simple2d -method PBS+STGCS` - experiments; `plot.py` - figures.
- `data/<map>.ps` - 120 instances per map (`[n robots][seed]`); `data/<map>-<method>.pkl` - results of the authors,
  `[n][seed] = (cost of every robot, run time)`; `data/<map>.gs` - graph sizes (Fig. 5).

## Notes

- `reserve` adds the waiting parts to the trajectory list that it receives, so a returned trajectory can start at
  t = 0 and end at `tmax`. The cost is stored before that and is the travel time from the start time to the arrival.
- `pip install -r requirements.txt` also installs `pydrake==0.2.1`, which is not Drake (a Riot Games API wrapper) and
  overwrites `pydrake/__init__.py`.
- The MOSEK options in `mrmp/graph.py` are built but not passed to `options`, so Drake runs with default settings.

## Docker (replication)

- `Dockerfile` (Python 3.12, Drake 1.36.0) - no MOSEK licence needed. `docker/free_solver.py` replaces `MosekSolver`
  at run time with the free solver that Drake chooses (Clarabel for the shortest paths).
- `docker/run_demo.sh` (default command) - 12 instances for 1 to 3 robots on each map; `docker/run_benchmark.py` -
  any part of the benchmark, resumable; `docker/check_solutions.py` - independent check (NumPy only);
  `docker/compare.py` - comparison with `data/*.pkl` and PASS/FAIL; `docker/run_cases.py` - Fig. 7(a) and 8(a).

```bash
docker build -t stgcs-iros .
docker run --rm stgcs-iros
```
