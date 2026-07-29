This guide explains how to run a simulated flight with our forked `PX4-Autopilot` flight stack (see [Software Onboarding](https://github.com/CU-Supersonic/PX4-Autopilot/wiki/Software-Onboarding-Guide) first). 

## Background
Software-In-The-Loop (SITL) is PX4's real flight code, running against a simulated aircraft instead of real hardware. This is how we test navigation/PID/control changes safely before anything goes near the real plane.

---

## Download Gazebo (Windows)
For real fixed-wing PID/navigation tuning we need to install **Gazebo**, which is PX4's full physics simulator. First, get into WSL mode inside of VS Code, then type:

**Bash (WSL):**
```bash
sudo apt-get update
sudo apt-get install curl lsb-release gnupg
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable noble main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
sudo apt-get update
sudo apt-get install gz-harmonic
```

> **Note:** since we installed Ubuntu 24.04 (`noble`) specifically, this should install cleanly — the `noble` codename in the source line above matches.

**Bash (WSL):**
```bash
cd ~/PX4-Autopilot
rm -rf build/px4_sitl_default
make px4_sitl_default
```

## Connecting QGroundControl (Windows)
By default, WSL2 runs its own separate virtual network, so QGC on Windows won't auto-detect the simulation. Rather than manually looking up an IP every time, fix this once at the OS level with **mirrored networking mode**, which makes Windows and WSL2 share `localhost`. This will allow QGC to automatically connect to the simulation whenever it is launched from the terminal.

- Search **"WSL Settings"** in the Windows Start menu (this is a separate Windows app, not Ubuntu/Gazebo/QGC)
- Go to **Networking** and select **Mirrored**
- Restart WSL fully by shutting down PowerShell.

**Powershell:**
```powershell
wsl --shutdown
```

- Then reopen Ubuntu. Once this is set, launching the simulation and opening QGC should allow them to auto-connect with no manual comm link setup.

**The old manual fallback** (only needed if mirrored mode isn't available/working):
1. In a separate WSL terminal: `ip addr | grep eth0` → copy the IP shown
2. QGC: **Q icon → Application Settings → Comm Links → Add** → Type `UDP`, Port `18570`, Target host = that IP → Connect
3. This IP changes every WSL restart, so you'd redo this each time — mirrored mode avoids that entirely.

## Launching the Simulation
Now that Gazebo is installed and has a ground station software to connect to through QGroundControl (ideally automatically using the steps above), the simulation can be launched!

### Standard Fixed-Wing Simulation

**Bash (WSL):**
```bash
make px4_sitl gz_rc_cessna
```

This is the standard fixed-wing (Cessna-style) test airframe. Once built, you'll land in PX4's own shell:

```
pxh>
```

From here, you can give the simulation instructions like:

```
commander takeoff
commander land
listener vehicle_local_position
```

If it errors with `unknown target`, run `make distclean` first, then try again. You'll see some harmless SDF/XML warnings and driver messages at startup (e.g. `LED: open /dev/led0 failed` which is expected since there's no real LED in simulation). 

### Advanced Fixed-Wing Simulation

Once `gz_rc_cessna` is working, we want to approach the advanced plane model for more accurate PID tuning and control-surface validation. It uses Gazebo's **Advanced Lift Drag** plugin instead of the basic one, which allows it to model angle of attack, sideslip, per-control-surface deflection, and stall behavior, rather than a simplified linear lift/drag curve. That makes sim results far more representative of how our actual airframe will respond.
 
Before building anything from source, the official PX4 docs (as of v1.15) warn that the Advanced Lift Drag plugin isn't part of the Gazebo distribution and that `gz_advanced_plane` "will not yet fly" without a manual source-build workaround. This is out of date and the plugin has shipped as part of the standard package since early Gazebo Harmonic (version 8, a.k.a. `gz-sim8`) releases. Confirm it's present before doing any extra work with:

**Bash (WSL)**
```bash
find /usr /opt -iname "*advanced*lift*drag*" 2>/dev/null
```
 
If that returns any files (headers, `.so` files, cmake config under `gz-sim-8/plugins/`), the plugin is already installed and you can launch the advanced sim:
 
**Bash (WSL)**
```bash
make px4_sitl gz_advanced_plane
```
 
> **Note:** Same as for `gz_rc_cessna`, prefix with `HEADLESS=1` if the Gazebo GUI doesn't render cleanly over WSLg.
 
If `find` comes back empty (older Gazebo version, e.g. Garden/gz-sim7 without a recent point release), the plugin genuinely needs to be compiled from Gazebo source and the resulting `.so` copied into `~/.gz/sim/plugins/` (see the [PX4 Gazebo Simulation docs](https://docs.px4.io/main/en/sim_gazebo_gz/) for that path).