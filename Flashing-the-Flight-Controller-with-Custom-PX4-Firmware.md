This guide covers how to build our forked `PX4-Autopilot` flight stack into firmware and flash it to the flight controller (see [Software Onboarding](https://github.com/CU-Supersonic/PX4-Autopilot/wiki/Software-Onboarding-Guide)).

## Background

WSL2 does not have direct access to USB/serial devices, so PX4's built-in `make ... upload` command will not work from inside WSL. Instead, we will build the firmware in WSL, then flash it using QGroundControl on Windows.

## Prerequisites

- WSL2 with Ubuntu 24.04 set up for PX4 development with the toolchain installed via `Tools/setup/ubuntu.sh` (see 
- Our PX4 fork cloned **inside the WSL filesystem** (e.g. `~/PX4-Autopilot`), not on a Windows-mounted drive (`/mnt/c/...`), or builds will be very slow and may hit permission errors
- QGroundControl installed on the **Windows** side (not just inside WSL)
- A Pixhawk 6c and USB cable

## Building the Firmware in WSL

- Open a WSL shell and go to the repo:

**Bash (WSL):**
```bash
cd ~/PX4-Autopilot
```

- Make sure submodules are up to date (easy to forget, causes odd build errors if skipped):

**Bash (WSL):**
```bash
git submodule update --init --recursive
```

- Build for the Pixhawk 6c target:

**Bash (WSL):**
```bash
make px4_fmu-v6c_default
```

- On success, the firmware file will be at:

```
~/PX4-Autopilot/build/px4_fmu-v6c_default/px4_fmu-v6c_default.px4
```

## Flashing via QGroundControl (Windows)

- If the Pixhawk is currently connected, unplug it.
- Open QGroundControl on Windows.
- Go to **Vehicle Setup → Firmware**.
- Plug in the Pixhawk 6c.
- Select **PX4 Flight Stack**, check **Advanced settings**, and choose **Custom firmware file...** from the dropdown.
- In the file picker, select the **Linux** location (penguin icon, usually near the bottom of the sidebar), then navigate to:

   ```
   Ubuntu\home\{your WSL username}\PX4-Autopilot\build\px4_fmu-v6c_default\px4_fmu-v6c_default.px4
   ```

Confirm and let QGC flash the board. Wait for "Upgrade complete."

## Verifying After Flash

- If QGC doesn't reconnect automatically after flashing, try unplugging the USB cable completely, waiting ~10 seconds, then reconnecting, or try using a different USB cable/port (some cables are charge-only)
- In QGC, check **Vehicle Setup → Firmware/Summary** to confirm the firmware version matches what you just built.
- Confirm vehicle type is set correctly (Plane).