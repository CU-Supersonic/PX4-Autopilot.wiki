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

### Launch the Fixed-Wing Simulation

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

If it errors with `unknown target`, run `make distclean` first, then try again. You'll see some harmless SDF/XML warnings and driver messages at startup (e.g. `LED: open /dev/led0 failed` which is expected since there's no real LED in simulation). Right now, it will also say:

```
WARN [health_and_arming_checks] Preflight Fail: No connection to the GCS
```

This means there is no connection to a ground control station, but this will clear after we allow it to connect with QGroundControl in the next step.

## Connecting QGroundControl (Windows)
By default, WSL2 runs its own separate virtual network, so QGC on Windows won't auto-detect the simulation. Rather than manually looking up an IP every time, fix this once at the OS level with **mirrored networking mode**, which makes Windows and WSL2 share `localhost`. This will allow QGC to automatically connect to the simulation whenever it is launched from the terminal.

- Search **"WSL Settings"** in the Windows Start menu (this is a separate Windows app, not Ubuntu/Gazebo/QGC)
- Go to **Networking** and select **Mirrored**
- Restart WSL fully by shutting down PowerShell.

**Powershell:**
```powershell
wsl --shutdown
```

- Then reopen Ubuntu.

Once this is set, just launch the simulation and open QGC; it should auto-connect with no manual comm link setup at all.

---

**The old manual fallback** (only needed if mirrored mode isn't available/working):
1. In a separate WSL terminal: `ip addr | grep eth0` → copy the IP shown
2. QGC: **Q icon → Application Settings → Comm Links → Add** → Type `UDP`, Port `18570`, Target host = that IP → Connect
3. This IP changes every WSL restart, so you'd redo this each time — mirrored mode avoids that entirely.