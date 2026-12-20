# isaac-fleet

Several mobile robots crossing a floor at the same time in Isaac Sim (RTX), each on its own A* path to its own goal, slowing down to let a neighbour pass.

![Five mobile robots crossing a warehouse floor](docs/fleet_mixed.gif)

Robots render in Isaac RTX. In `fleet_mixed.py` poses are set directly along the planned paths: no Nav2, no learned policy, no wheel physics.

## Demos

| Script | What it really shows | Measured result |
|---|---|---|
| `scripts/fleet_mixed.py` | Jackal, Dingo, Create 3, TurtleBot 3 (and an optional TidyBot) each follow their own A* path across a floor, with a speed-based yield rule. Poses are set along the path. | No result logged: no log with goals reached or conflicts. It writes `paths.json` with the planned paths. |
| `scripts/jetbot_fleet_nav.py` | Three Jetbots driven by wheel commands through Isaac's differential controller on A* paths, with or without the yield rule (`--yield-rule off`) | No finished result. |

## ROS 2 topics and TF

None. Neither script uses ROS 2, Nav2 or tf: paths are planned inside the script on a 0.1 m grid. For a Nav2 run in Isaac with topics and tf, see [isaac-navigation](https://github.com/darshmenon/isaac-navigation).

## Status (read this first)

- **Scripted, not Nav2, not a learned policy.** Paths come from a simple A* planner on a 0.1 m grid over known obstacles. There is no mapping, no localisation, no costmap.
- `scripts/fleet_mixed.py` (Jackal, Dingo, Create 3, TurtleBot 3 and an optional TidyBot): the robot poses are **set directly** along the path. The wheels do not turn and there is no physics between robots. It writes `paths.json` (the planned paths in metres).
- `scripts/jetbot_fleet_nav.py` (three Jetbots): driven by wheel commands through Isaac's differential controller, with the same A* paths.
- **Yielding** is a speed rule: a robot with a higher index slows down when a lower-index robot is within about 1 m. It is not a crossing protocol and does not resolve every conflict. The `--yield-rule off` option on the Jetbot script is the baseline without it.
- **Not done:** multi-agent path finding, deadlock handling, a fleet manager, an Open-RMF bridge, a Nav2 fleet.
- Neither script has been run in the form in this repository: they are cleaned copies of scripts that ran on one machine (Isaac Sim 4.5 from pip, an RTX GPU with 12 GB). Open the frames before using a result.

## Requirements

- Ubuntu 22.04, an NVIDIA RTX GPU (12 GB was enough) with a recent driver, about 15 GB of RAM and 30 GB of free disk. One Isaac job uses about 7 GB of RAM, so run one at a time.
- Python 3.10 and an internet connection (the first start downloads extensions, and robots and worlds load from NVIDIA's asset server).

## Install

```bash
git clone https://github.com/darshmenon/isaac-fleet.git && cd isaac-fleet
python3 -m venv env && . env/bin/activate
pip install "isaacsim[all,extscache]==4.5.0" --extra-index-url https://pypi.nvidia.com
pip install pillow numpy
export OMNI_KIT_ACCEPT_EULA=YES      # accepts NVIDIA's Isaac Sim licence terms
```

The first start compiles shaders and can take several minutes. Later starts are much faster.

## Launch

Run from the `scripts/` folder with the venv active. Results go to `--out`.

```bash
cd scripts
export ISAAC_ASSETS_ROOT=https://omniverse-content-production.s3-us-west-2.amazonaws.com/Assets/Isaac/4.5/Isaac/
export RENDER_ENV=${ISAAC_ASSETS_ROOT}Environments/Simple_Warehouse/warehouse.usd   # optional world, a warehouse suits groups of robots
python fleet_mixed.py --out out                      # five mobile robots, one A* path each
python jetbot_fleet_nav.py --out out_jetbot          # three Jetbots driven by wheel commands
python jetbot_fleet_nav.py --out out_off --yield-rule off   # same without the yield rule
```

Options for `fleet_mixed.py`: `--out` (folder), `--max-steps` (stop after this many steps), `--every` (use every n-th step). `TIDYBOT_USD` adds a TidyBot if you have it as a USD file. Output goes to `--out`; `fleet_mixed.py` also writes `paths.json` with the planned paths.

## Troubleshooting

| Problem | Fix |
|---|---|
| First start looks frozen | It is compiling shaders, wait up to 10 minutes. |
| Out of memory or the machine freezes | Run one job at a time. Cap it: `systemd-run --user -p MemoryMax=6500M -p RuntimeMaxSec=3600 <command>`. |
| Robot or world does not load | Check the network and that `ISAAC_ASSETS_ROOT` ends in `/Isaac/`. The sister repo isaac-worlds has a script that checks the asset paths. |
| Images are dark or black | The materials were still loading. Run again, and try a warehouse world. |
| `ffmpeg` not found | `sudo apt install ffmpeg`; the scripts call it. |
| Robots appear tiny or outside the frame | Use a larger world such as the warehouse, the Simple Room is small. |

## Credits

- NVIDIA Isaac Sim 4.5 (RTX rendering), and the Jackal, Dingo, Create 3, TurtleBot 3 and Jetbot models from NVIDIA's Isaac asset server (loaded from the server by URL, not part of this repository, under NVIDIA's asset terms). 
- Environments are loaded from `RENDER_ENV` and carry their own terms.
- Nav2, slam_toolbox and rtabmap_ros are not used here; they are used in [isaac-navigation](https://github.com/darshmenon/isaac-navigation).

MIT licence for the scripts, see [LICENSE](LICENSE).

## Works well with

| Repo | How |
|---|---|
| [isaac-navigation](https://github.com/darshmenon/isaac-navigation) | navigation in Isaac |

More robotics tools and stacks: [github.com/darshmenon](https://github.com/darshmenon?tab=repositories). If this helps you, a star on the repos you use is appreciated.
