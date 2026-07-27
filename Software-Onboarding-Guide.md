This guide will help get you started working in a PX4 development environment, running our club's fork of the PX4 flight stack in simulation. 

---

## 1. Flight Software Overview

Our flight controller (i.e. the "brain" our our avionics package) is a **Pixhawk 6c** which supports both **PX4** and **ArduPilot** (the two dominant open-source autopilot flight stacks). We chose **PX4** because:
- Its architecture is built around small, swappable modules communicating over a message bus (uORB), which makes it the more approachable stack for writing our own custom navigation/PID/telemetry code without touching the safety-critical plumbing (sensor drivers, state estimation, failsafes, etc.).
- It pairs natively with **QGroundControl (QGC)**, a ground control software that our team has more experience using.
- We're already using a Pixhawk 6c, which is squarely in PX4's supported hardware ecosystem.

ArduPilot remains a legitimate alternative (older, larger community, strong fixed-wing heritage, and Mission Planner's deeper log-analysis tools are genuinely powerful), but PX4's modularity fits our specific goal of writing meaningful custom code as students.

### 1.1. PX4 Flight Stack Explained

PX4 is built as many small, independent modules that all communicate through a shared publish-subscribe message bus called **uORB**. Any module can publish data (e.g. "here's the current altitude") or subscribe to data it needs (e.g. "give me altitude whenever it updates"), without knowing or caring which other module produced it. This is why PX4 fits our goal: we can add our own modules that plug into this same bus, without touching or rewriting the modules already there.

The flow of data for our avionics package (i.e. sensors in to control surfaces out) looks like this:

```
Sensors (IMU, GPS, airspeed, barometer, magnetometer)
        ▼
   EKF2 (state estimator)
        ▼
Position/guidance logic (includes TECS)
        ▼
  Attitude control
        ▼
    Rate control
        ▼
 Control allocation (actual servo deflections & throttle)
```

**Sensors:** This layer is where we get our *raw* IMU (accelerometer/gyro), GPS, airspeed, barometer (altitude), magnetometer (heading), and any other sensor data, and is therefore the foundation of the stack. 

**EKF2 (Extended Kalman Filter, v2):** This layer is PX4's state estimator which fuses all the noisy, imperfect sensor readings into a single best-guess answer to "where am I, which way am I pointed, and how fast am I actually going." Every other module downstream consumes *this* estimate, not raw sensor data. This is also the layer we generally don't want to rewrite since it's the most safety-critical and heavily validated part of the whole stack.

**Position/Guidance Logic:** This layer decides what the plane should be doing next (e.g. "hold this altitude", "fly to this waypoint", "hold this airspeed") and turns that into concrete pitch/roll/throttle *targets*. Within this layer is the **Total Energy Control System (TECS)**, which is arguably the single most relevant piece of code in the entire stack for our specific goal because it's the logic that decides how throttle and pitch work together to hit a target airspeed and altitude simultaneously (i.e. deciding how aggressively to trade altitude for speed, and how much throttle margin to hold in reserve).

**Attitude Control:** This layer takes input targets from the position/guidance layer (e.g. "hold this altitude") and converts them into actual roll/pitch/yaw commands (e.g. "deflect elevator down by 0.1 rad"). This is one of the modules we'd realistically write custom logic into or heavily retune.

**Rate Control:** Converts commands form the attitude control layer (e.g. "deflect elevator down by 0.1 rad") into raw angular-rate commands (e.g. "deflect elevator down at 0.5 rad/s").

**Control Allocation:** Maps those abstract commands from the attitude and rate control layers onto our actual physical hardware. Relevant if we want to optimize control-surface usage specifically to minimize drag at speed.

When it comes to our custom code, we don't need to touch sensors, EKF2, or (usually) control allocation layers because those are the validated, safety-critical plumbing. Our actual work (e.g. PID tuning, TECS tuning, custom nav behavior, custom logging/telemetry, etc.) lives in the position/guidance, attitude control, and rate control layers as PX4 modules that read and write to the same uORB bus as everything else.

---

## 2. GitHub Setup

We use GitHub for version control because it's the industry standard (both PX4 and ArduPilot are both developed there), it's free, and it lets the whole team collaborate without stepping on each other's code. Our code lives under a **GitHub Organization** (not a personal account), so that access/ownership isn't tied to any one student and can be passed down to new leadership following graduations. 

### 2.1. The PX4-Autopilot Repository

The `PX4-Autopilot` repository was **forked** from the real `PX4/PX4-Autopilot` repo into our org. A fork is just a *snapshot*, so it does not automatically receive updates from the real PX4 project. To pull in upstream fixes later, we sync manually. However, this should never be done without the permission of a software team lead. Because the code in this repo is flight-critical, the following restrictions have been put in place to protect it from unintended damage.
- Only members on the Flight Software team within the GitHub can create issues, pull requests, or test branches from `main`. This is to ensure that those abilities are only given to members who have been properly onboarded. 
- The `main` branch is our **protected, flight-ready** branch, so no one on the Flight Software team can push directly to it. Instead, we have implemented a branch protection rule such that all changes to `main` must go through a **Branch → Pull Request (PR) → Review → Merge** workflow. This means that in order to make any changes to `main`, you must first create a test branch, make your changes within that test branch, then submit a pull request that another Flight Software team member will manually review, test, and approve to merge with `main`. This allows for a second pair of eyes to review and potentially catch any small mistakes, and ensures that no single person can push untested code straight to the protected, flight-ready branch.
- 

### Cloning the Repository
To clone the `PX4-Autopilot` repo onto your local workspace, make sure you are in the folder you want the repo to live in, then type the following into the terminal.

```bash
git clone https://github.com/CU-Supersonic/PX4-Autopilot.git
```

Once cloned locally, your repo has two remotes:
- **`origin`** — our org's fork. You push your work here.
- **`upstream`** — the real PX4 repo. You never push here (you don't have permission anyway). You only *fetch/merge* from it, to pull in PX4's upstream bug fixes.

```bash
git remote add upstream https://github.com/PX4/PX4-Autopilot.git
git fetch upstream --tags
```

> **Note:** After adding the upstream remote, make sure you fetch tags (`--tags`), otherwise PX4's version reports as `v0.0.0`, which can cause QGroundControl to falsely prompt for a firmware update.

### Making Changes to the Repository
To make changes to the repo, you first need to create a test branch off of `main` so you can safely make changes and test them without breaking `main`. For example, if you wanted to create a test branch to tune the airspeed gains in TECS, you would type the following into the terminal.

```bash
git checkout -b test/insert-branch-name   # Builds and switches to new test branch called "insert-branch-name"
```

This both builds the new test branch (`-b`) and switches you into it, but if the test branch already exists and you just wanted to switch into it, you would just type the following.

'''bash
git checkout test/insert-branch-name   # Switches to an existing test branch called "insert-branch-name"
''' 

> **Note:** The test branch does not necessarily need to begin with `test/`, but it is good practice to name test branches according to what they are fore. For example, if testing a new feature you could use `feature/`, or if fixing something broken that was pushed to main, you could use `fix/'.

```bash
git commit -a -m "Describe what changed"
git push -u origin feature/short-description   # The "-u" is only needed on the first push on this branch
```

Then open a Pull Request on GitHub (`PX4-Autopilot` Repo → "Compare & pull request" banner), get at least one teammate's approval, and merge.

---

## 3. Development Environment Setup (Windows)

PX4's build tools and simulators are built and tested primarily for **Ubuntu Linux**. On Windows, we develop inside **WSL2** (Windows Subsystem for Linux) which is a real Ubuntu environment running alongside Windows.

### 3.1 Install Git (Windows)
Windows does not have Git installed by default, and even though we will work inside WSL which does have Git installed by default, it is good to have Git installed if you don't already.
- Download from **https://git-scm.com/downloads** and install with defaults.

### 3.2 Install WSL2 — with Ubuntu 24.04 specifically
Open Windows Powershell as an Administrator and type the following.
```powershell
wsl --install -d Ubuntu-24.04
```
We install Ubuntu 24.04 specifically because PX4's toolchain and Gazebo (our fixed-wing simulator, §4.1) officially target Ubuntu 22.04/24.04. Plain `wsl --install` grabs whatever Ubuntu release is newest which can easily be ahead of what Gazebo's package repos support yet.

Restart your computer when prompted. On first launch, Ubuntu will prompt you to create a username and password. This becomes your normal (non-root) user automatically. 

> **Note:** Typing a password shows nothing on screen. This is normal Linux behavior to protect your password, not a bug. Keep typing and press Enter.

Once it's up, confirm you're on the right version by typing the following, which should print `noble` (Ubuntu 24.04's codename).
```bash
lsb_release -cs
```

### 3.3 If you're logged in as `root` instead of your own user
Installing with `-d Ubuntu-24.04` should prompt you through creating a normal user automatically, but occasionally (e.g. if the distro was installed a different way, or the prompt got skipped) you can end up dropped into the `root` account instead. Check with:
```bash
whoami
```
If it says `root`, fix it by typing the following.
```bash
adduser yourname
usermod -aG sudo yourname
nano /etc/wsl.conf
```
Add to the file:
```
[user]
default=yourname
```
Save (`Ctrl+O`, Enter, `Ctrl+X`), then fully restart WSL:
```bash
exit
```
```powershell
wsl --shutdown
```
Reopen Ubuntu and confirm `whoami` shows your username. **Do all future work under this normal user, not root**; some build scripts specifically misbehave when run as root.

### 3.4 Using WSL Inside of VS Code
- Install the WSL extension inside of VS Code. 
- Click the two arrows pointing at each other on the very bottom left corner of VS Code to "Open a Remote Window". This should make the top search bar open a drop-down menu, and you want to click on "Connect to WSL using Distro..." then "Ubuntu-24.04". 
- The bottom left corner should now say "WSL: Ubuntu-24.04".

### 3.5 Clone the Repo and Run Setup
Once you are in WSL mode inside of VS Code, type the following into the terminal.
```bash
cd ~
git clone https://github.com/CU-Supersonic/PX4-Autopilot.git
cd PX4-Autopilot
git remote add upstream https://github.com/PX4/PX4-Autopilot.git
git fetch upstream --tags

git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"

bash ./Tools/setup/ubuntu.sh
```
The setup script installs the full build toolchain. It takes a while and will prompt you to confirm a few things; acknowledge as it goes. After it finishes, fully restart WSL (some changes need this to apply).
```bash
exit
```
```powershell
wsl --shutdown
```

---

## 4. Building & Running PX4 in Simulation

Software-In-The-Loop (SITL) is PX4's real flight code, running against a simulated aircraft instead of real hardware. This is how we test navigation/PID/control changes safely before anything goes near the real plane.

## 4.1 Downloading Gazebo (Windows)

For real fixed-wing PID/navigation tuning we need to install **Gazebo**, which is PX4's full physics simulator. First, get into WSL mode inside of VS Code, then type the following.

```bash
sudo apt-get update
sudo apt-get install curl lsb-release gnupg
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable noble main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
sudo apt-get update
sudo apt-get install gz-harmonic
```

> **Note:** since we installed Ubuntu 24.04 (`noble`) specifically in §3.2, this should install cleanly — the `noble` codename in the source line above matches.

```bash
cd ~/PX4-Autopilot
rm -rf build/px4_sitl_default
make px4_sitl_default
```

### Launch the fixed-wing simulation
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

## 4.2 Connecting QGroundControl (Windows)
By default, WSL2 runs its own separate virtual network, so QGC on Windows won't auto-detect the simulation. Rather than manually looking up an IP every time, fix this once at the OS level with **mirrored networking mode**, which makes Windows and WSL2 share `localhost`. This will allow QGC to automatically connect to the simulation whenever it is launched from the terminal.

- Search **"WSL Settings"** in the Windows Start menu (this is a separate Windows app, not Ubuntu/Gazebo/QGC)
- Go to **Networking** and select **Mirrored**
- Restart WSL fully by typing `wsl --shutdown` in PowerShell, then reopen Ubuntu.

Once this is set, just launch the simulation and open QG; it should auto-connect with no manual comm link setup at all.

**The old manual fallback** (only needed if mirrored mode isn't available/working):
1. In a separate WSL terminal: `ip addr | grep eth0` → copy the IP shown
2. QGC: **Q icon → Application Settings → Comm Links → Add** → Type `UDP`, Port `18570`, Target host = that IP → Connect
3. This IP changes every WSL restart, so you'd redo this each time — mirrored mode avoids that entirely.

---

## 5. Common Issues

| Symptom | Cause | Fix |
|---|---|---|
| `git: command not found` (Windows) | Git isn't installed/on PATH (unlike macOS, Windows doesn't ship it) | Install from git-scm.com, fully restart terminal |
| `Author identity unknown` on commit | Git needs your name/email once per machine/user | `git config --global user.name/email` |
| `fatal: no upstream branch` on push | New branch isn't linked to a remote branch yet | `git push -u origin branch-name` |
| Password typing shows nothing | Normal Linux security behavior | Just type blind, press Enter |
| `make px4_sitl` builds but never reaches `pxh>` | Default simulator (jMAVSim/Gazebo) missing dependencies (Java/Gazebo libs) | Use `make px4_sitl none_iris` (no sim) or `make px4_sitl_sih sihsim_quadx` (self-contained) |
| QGC prompts "update firmware" | Fork is missing version tags, reports as `v0.0.0` | `git fetch upstream --tags`, then rebuild. Don't click through — there's no real firmware to flash on SITL |
| QGC shows nothing / can't connect to WSL sim | WSL2 has its own network, doesn't auto-broadcast to Windows | Enable **mirrored networking mode** (WSL Settings → Networking → Mirrored) so `localhost` works both ways; or fall back to manually adding a UDP comm link using WSL's `eth0` IP, port 18570 |
| Logged in as `root` in WSL | Setup skipped normal user creation | Create a user with `adduser`, add to `sudo` group, set as default in `/etc/wsl.conf` |
| `apt-get install gz-harmonic` says "unable to locate package" | Your Ubuntu codename (`lsb_release -cs`) is too new for Gazebo's repo | Hardcode `noble` in the Gazebo apt source line instead of relying on auto-detection |
| Gazebo install fails: `python3-gz-math7 Depends python3 (< 3.13)` | Your Ubuntu release ships a Python version too new for Gazebo's bindings (happens on brand-new Ubuntu releases, e.g. a release grabbed by `wsl --install` right after it comes out) | Don't fight it — install a dedicated `Ubuntu-24.04` distro (`wsl --install -d Ubuntu-24.04`) and redo setup there |
| `make px4_sitl_sih` / `make px4_sitl gz_rc_cessna` builds but exits with no `pxh>` | Missing a vehicle-model argument (both build systems need to know *what* to simulate) | Always specify a target, e.g. `sihsim_quadx` or `gz_rc_cessna` — not just the bare build command |
