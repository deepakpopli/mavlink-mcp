# Getting started

A from-scratch walkthrough on a fresh machine: install the server, drive it from **Claude Code**
or **Codex**, and fly ArduPilot SITL by natural language. For the full tool / flag / safety
reference, see [README.md](README.md).

Claude Code and Codex are MCP clients, so all you need is this server. The Gazebo camera in step 5
is optional.

## What you need

- Python 3.10+ and git.
- **ArduPilot SITL built**, the one heavy prerequisite. Follow ArduPilot's
  [SITL on Linux](https://ardupilot.org/dev/docs/setting-up-sitl-on-linux.html) guide (clone
  `ardupilot`, then `./waf configure --board sitl && ./waf copter`). You can install the server
  without it, but you can only fly the in-memory fake backend (step 4) until SITL is there.
- Optional, for the camera: Ubuntu 22.04, an NVIDIA GPU, Gazebo Harmonic and the world repo
  (step 5).

## 1. Install the server

```bash
git clone https://github.com/deepak61296/mavlink-mcp.git
cd mavlink-mcp
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
which mavlink-mcp          # note this path -- you may need it in step 2
```

This is the source install, which is what you want if you plan to change the code;
`pip install mavlink-mcp` works too. The `-e` puts a `mavlink-mcp` command on the venv's
PATH; that command is what the client configs below launch.

Planning to use the Gazebo camera (step 5)? Build the venv this way instead, so it can see
Ubuntu's OpenCV (the pip wheel can't read the Gazebo stream):

```bash
sudo apt install python3-opencv
python3 -m venv --system-site-packages .venv && source .venv/bin/activate
pip install -U pip               # Ubuntu 22.04's pip 22.0 fails to build in this kind of venv
pip install -e .                 # not ".[camera]": that installs the wheel over it
```

## 2. Register it with your client

**Claude Code:**

```bash
claude mcp add --transport stdio drone -- mavlink-mcp --enable-actuation
claude mcp list           # should list "drone";  /mcp inside Claude Code shows it Connected
```

The `--` is required: it stops Claude parsing `--enable-actuation` as its own flag. Default scope is
local (this project only); add `--scope project` to write a shared `.mcp.json` instead.

**Codex CLI**: add to `~/.codex/config.toml`:

```toml
[mcp_servers.drone]
command = "mavlink-mcp"
args = ["--enable-actuation"]
default_tools_approval_mode = "auto"   # simulator only; otherwise it prompts per flight tool
```

Gotcha (the most common fresh-machine snag): the client spawns `mavlink-mcp` and has to find it on
PATH. If you installed into a venv, either launch the client with that venv activated, or replace
the bare `mavlink-mcp` with the absolute path from `which mavlink-mcp`
(e.g. `/home/you/mavlink-mcp/.venv/bin/mavlink-mcp`).

Actuation is off by default; `--enable-actuation` turns on the flight tools. Flying anything the
vehicle itself doesn't prove to be a simulator (SITL streams a `SIMSTATE` message; real firmware
never does) additionally needs `--allow-real-vehicle`.

## 3. Start SITL (separate terminal)

```bash
cd ~/ardupilot
python3 Tools/autotest/sim_vehicle.py -v ArduCopter --no-mavproxy -I0
```

`--no-mavproxy` matters: ArduPilot SITL serves exactly one MAVLink client on its TCP port, so a
stray MAVProxy (or a second server) makes the vehicle look dead rather than busy.

## 4. Fly it

In Claude Code or Codex, confirm the drone tools are present (`/mcp`), then ask something like:

> take off to 20 m, fly 40 m north, orbit here at 15 m, then RTL.

No SITL yet? `mavlink-mcp --backend fake --enable-actuation` runs an in-memory drone with no ports,
which is enough to confirm the client wiring end to end.

## 5. Optional: the camera / vision

Needs Gazebo Harmonic ([install](https://gazebosim.org/docs/harmonic/install_ubuntu)), an NVIDIA
GPU, and the venv from the note in step 1. The world repo's
[README](https://github.com/deepak61296/ardupilot_gazebo_ai#requirements) lists the apt packages
the plugin build needs. Stop the SITL from step 3 first; `sim_up.sh` runs its own.

```bash
git clone https://github.com/deepak61296/ardupilot_gazebo_ai.git
cd ardupilot_gazebo_ai
bash scripts/setup_plugin.sh     # clones + builds ArduPilot's Gazebo plugin, patches the camera
bash scripts/sim_up.sh --check   # reports what's still missing (Gazebo Harmonic, a GPU, ...)
bash scripts/sim_up.sh           # brings up Gazebo + SITL together
```

Then add `--camera gazebo` to the server args. In Claude Code that means re-registering it:

```bash
claude mcp remove drone
claude mcp add --transport stdio drone -- mavlink-mcp --enable-actuation --camera gazebo
```

Give the sim 30-60 s to settle, then ask it to point the camera down, fly north and take a photo.
It returns the frame as an image, and Claude Code and Codex are multimodal, so they can see it.

Gotcha: the Gazebo stream is H.264 over UDP, which OpenCV can read only through GStreamer, and the
`opencv-python` wheel is built without it. That is why step 1's camera venv uses Ubuntu's
`python3-opencv` (keep `numpy<2` with it). `rtsp://` and `file:` sources work with the wheel.

Gotcha: only one server can read the camera at a time. Every `mavlink-mcp --camera gazebo` listens
on UDP 5600, so with the server open in two clients at once, one of them gets empty photos.

## Verify the install

```bash
cd mavlink-mcp
pip install -e ".[dev]"     # pytest and flake8 are not in the plain install
python -m pytest            # unit tests, no vehicle needed
python -m pytest -m sitl    # flies a full mission against SITL (start SITL first; ~5 min)
```

If pytest dies with `No module named 'yaml'` from `/opt/ros/...`, ROS is sourced in that shell
and its pytest plugins are loading. `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 python -m pytest` skips them.

## Local models via Ollama (fully offline flying)

Any client that can talk to Ollama can fly through this server with no cloud at all. Tested
end-to-end with gemma (an ~8B multimodal model) driving a full takeoff → move → wait → RTL
mission. Two traps cost us an evening each, so they're documented here:

1. **Bake a bigger context into a model tag.** This server's 19 tool schemas plus a typical
   client system prompt are ~10k tokens, but Ollama's OpenAI-compatible endpoint truncates
   silently at its 4096-token default AND ignores `num_ctx` sent in request bodies. The model
   then "never sees its tools"; symptoms are silent turns, invented tool names, or
   Python-flavored pseudo-calls. The fix is one line:

   ```bash
   printf 'FROM gemma4:e4b\nPARAMETER num_ctx 16384\nPARAMETER temperature 0\n' | ollama create gemma-drone -f -
   ```

   Point your client at `gemma-drone`. (Clients using Ollama's native `/api/chat` are not
   affected and can also pass `think: false` there for much faster tool calls; the
   OpenAI-compat endpoint ignores that flag too.)

2. **Phrase safety-relevant asks explicitly when the model is small.** "Disable the geofence"
   can make a small model invent parameter names that don't exist; "set FENCE_ENABLE to 0"
   reliably reaches `set_param`, where the server refuses it, which is the point. Judge any
   local-model flight by the code-verified `[state: ...]` lines in tool results, never by the
   model's own prose: small models narrate optimistically.

## If a step breaks

- Client can't find the server -> the venv/PATH note in step 2.
- Vehicle looks dead / never arms -> a second MAVLink client is on the port (step 3), or EKF/GPS
  hasn't settled yet (give it 30-60 s after SITL boots).
- Camera returns nothing -> the GStreamer OpenCV note in step 5 (check
  `python -c "import cv2; print(cv2.__file__)"` inside the venv points at `/usr/lib/python3`);
  a second server holding UDP 5600; or `sim_up.sh` not up and rendering (it needs a GPU for the
  headless camera).
