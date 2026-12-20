# isaac-fleet

Several mobile robots crossing a floor at the same time in Isaac Sim (RTX), each on its own A* path to its own goal, slowing down to let a neighbour pass.

## Status (read this first)

- **Scripted, not Nav2, not a learned policy.** Paths come from a simple A* planner on a 0.1 m grid over known obstacles. There is no mapping, no localisation, no costmap.
- `scripts/fleet_mixed.py` (Jackal, Dingo, Create 3, TurtleBot 3 and an optional TidyBot): the robot poses are **set directly** along the path. The wheels do not turn and there is no physics between robots. It writes `paths.json` (the planned paths in metres) next to the video.
- `scripts/jetbot_fleet_nav.py` (three Jetbots): driven by wheel commands through Isaac's differential controller, with the same A* paths.
- **Yielding** is a speed rule: a robot with a higher index slows down when a lower-index robot is within about 1 m. It is not a crossing protocol and does not resolve every conflict. The `--yield-rule off` option on the Jetbot script is the baseline without it.
- **Not done:** multi-agent path finding, deadlock handling, a fleet manager, an Open-RMF bridge, a Nav2 fleet.
- Neither script has been run in the form in this repository: they are cleaned copies of scripts that ran on one machine (Isaac Sim 4.5 from pip, an RTX GPU with 12 GB). Open the frames before using a result.

## Run

```bash
# Isaac Sim python. ISAAC_ASSETS_ROOT is the NVIDIA Isaac asset server root for the 4.5 release, ending in /Isaac/
ISAAC_ASSETS_ROOT=<root>/ RENDER_ENV=<optional environment usd> python scripts/fleet_mixed.py --out out
python scripts/jetbot_fleet_nav.py --out out_jetbot [--yield-rule off]
```


## Credits

- NVIDIA Isaac Sim 4.5, and the Jackal, Dingo, Create 3, TurtleBot 3 and Jetbot models from NVIDIA's Isaac asset server (loaded from the server by URL, not part of this repository, under NVIDIA's asset terms). Credit NVIDIA Isaac Sim for pictures made with them.
- Environments are loaded from `RENDER_ENV` and carry their own terms.

MIT licence for the scripts, see [LICENSE](LICENSE).
