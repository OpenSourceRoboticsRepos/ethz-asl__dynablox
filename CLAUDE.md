# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Dynablox (Schmid et al., RA-L 2023): online, class-agnostic detection of moving objects in LiDAR
point clouds using a voxblox TSDF map plus "ever-free" voxel bookkeeping. A ROS 1 (Noetic, Ubuntu
20.04) catkin workspace of three packages:

- `dynablox/` - core C++ library (no ROS node): `processing/preprocessing` (range filtering, point to
  block/voxel mapping), `processing/ever_free_integrator` (which voxels have been free with high
  confidence, with burn-in/temporal buffer/neighbour margin), `processing/clustering` (wavefront
  clustering of points in ever-free voxels), `processing/tracking`, and `evaluation/` (DOALS ground-truth
  reader `ground_truth_handler`, point/cluster/object-level IoU/precision/recall in `evaluator`).
- `dynablox_ros/` - the `motion_detector` node (`src/motion_detector.cpp`: subscribes `pointcloud`,
  looks up `map`->sensor TF, runs preprocessing -> clustering -> tracking -> ever-free update -> TSDF
  integration, optionally evaluates and shuts down after `shutdown_after` evaluated frames),
  visualizers, launch files, `config/motion_detector/default.yaml` (all parameters), data download
  scripts and Python evaluation (`src/evaluation/evaluate_data.py`, `data_tools.py`).
- `drift_simulation/` - odometry drift simulator / pre-computed drift rollouts for robustness experiments.

Dependencies (from `https.rosinstall` / `ssh.rosinstall`): voxblox (branch `dynablox/release`),
lidar_undistortion (branch `dynablox/release`), ouster-ros, catkin_simple, minkindr(_ros),
eigen/gflags/glog/protobuf catkin wrappers, etc.

## Build

```bash
cd ~/catkin_ws/src && git clone https://github.com/ethz-asl/dynablox.git
vcs import . < ./dynablox/https.rosinstall --recursive
catkin config --extend /opt/ros/noetic --cmake-args -DCMAKE_BUILD_TYPE=RelWithDebInfo --merge-devel
catkin build dynablox_ros
```

## Run

`roslaunch dynablox_ros run_experiment.launch bag_file:=<DOALS>/hauptgebaeude/sequence_1/bag.bag
evaluate:=true ground_truth_file:=<...>/indices.csv eval_output_path:=<dir> visualize:=false`
plays the bag (`play_doals_data.launch`: rosbag play + lidar_undistortion remapping
`/os1_cloud_node/points` -> `/pointcloud`) and runs the motion detector. With `evaluate:=true` the node
writes `scores.csv`, `timings.txt`, `config.txt`, `clouds.csv` to the output dir (a timestamped subdir
if the dir already exists) and exits after the 10 annotated DOALS frames.
`python3 dynablox_ros/src/evaluation/evaluate_data.py <dir>` prints object IoU/precision/recall per
sequence (sequence identified from the ground-truth path in `config.txt`).

Data: `dynablox_ros/scripts/download_doals_data.sh` uses `robotics.ethz.ch/~asl-datasets`, which no
longer responds; DOALS is now on the ETH Research Collection (doi:10.3929/ethz-c-000788171), scene zips of
7.5-10 GB. `docker/fetch_doals_sequence.sh <dir> <scene> <seq>` downloads a single sequence from there.

## Docker

- `Dockerfile` (upstream, untouched): osrf/ros:noetic-desktop-full + zsh, clones dynablox and
  vcs-imports dependencies, builds spdlog; does not build the workspace. Its recursive import of
  catkin_grpc (full grpc history + submodules) took > 55 min here and was cancelled.
- `docker/Dockerfile.demo`: standalone, `FROM osrf/ros:noetic-desktop-full`; deps from
  `docker/demo.rosinstall` (no catkin_grpc/numpy_eigen, ouster-ros pinned to v0.10.0), spdlog v1.11.0,
  local checkout, `catkin build -j3 dynablox_ros`, default command `docker/demo/run_demo.bash`.
- `docker/demo/run_demo.bash`: starts a roscore on port 11300+ROS_DOMAIN_ID, runs
  `run_experiment.launch` headless with evaluation for every sequence under `/data/DOALS`, then prints the
  repository's object-level table, point-level metrics, `timings.txt`, and `[demo] RESULT: PASS|FAIL`.

```bash
docker build --progress=plain -f docker/Dockerfile.demo -t osrr/ethz-asl__dynablox:demo .
docker/fetch_doals_sequence.sh ~/data/DOALS hauptgebaeude 1
docker run --rm --name osrr_dynablox -e ROS_DOMAIN_ID=262 -v ~/data/DOALS:/data/DOALS:ro \
  -v ~/dynablox_output:/output osrr/ethz-asl__dynablox:demo
```

CPU only; no GPU code in this repository.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/ethz-asl__dynablox:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/ethz-asl__dynablox:demo osrr/ethz-asl__dynablox:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
