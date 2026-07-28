This guide covers how to build our forked `PX4-Autopilot` flight stack into firmware and flash it to the flight controller (see [Software Onboarding](https://github.com/CU-Supersonic/PX4-Autopilot/wiki/Software-Onboarding-Guide)).

## Background

WSL2 does not have direct access to USB/serial devices, so PX4's built-in `make ... upload` command will not work from inside WSL. Instead, we will build the firmware in WSL, then flash it using QGroundControl on Windows.

## Prerequisites

- WSL2 with Ubuntu 24.04 set up for PX4 development with the toolchain installed via `Tools/setup/ubuntu.sh` (see 
- Our PX4 fork cloned **inside the WSL filesystem** (e.g. `~/PX4-Autopilot`) — not on a Windows-mounted drive (`/mnt/c/...`), or builds will be very slow and may hit permission errors
- QGroundControl installed on the **Windows** side (not just inside WSL)
- A Pixhawk 6c and USB cable

## Part 1: Building the Firmware in WSL

1. Open a WSL shell and go to the repo:
   ```bash
   cd ~/PX4-Autopilot
   ```
2. Make sure submodules are up to date (easy to forget, causes odd build errors if skipped):
   ```bash
   git submodule update --init --recursive
   ```
3. Build for the Pixhawk 6c target:
   ```bash
   make px4_fmu-v6c_default
   ```
4. On success, the firmware file will be at:
   ```
   ~/PX4-Autopilot/build/px4_fmu-v6c_default/px4_fmu-v6c_default.px4
   ```

## Part 2: Flashing via QGroundControl (Windows)

1. If the Pixhawk is currently connected, unplug it.
2. Open QGroundControl on Windows.
3. Go to **Vehicle Setup → Firmware**.
4. Plug in the Pixhawk 6c.
5. Select **PX4 Flight Stack**, check **Advanced settings**, and choose **Custom firmware file...** from the dropdown.
6. In the file picker, select the **Linux** location (penguin icon, usually near the bottom of the sidebar), then navigate to:
   ```
   Ubuntu\home\{your WSL username}\PX4-Autopilot\build\px4_fmu-v6c_default\px4_fmu-v6c_default.px4
   ```
7. Confirm and let QGC flash the board. Wait for "Upgrade complete."

## Part 3: Verifying After Flash

1. If QGC doesn't reconnect automatically after flashing, try:
   - Unplugging the USB cable completely, waiting ~10 seconds, then reconnecting
   - Using a different USB cable/port (some cables are charge-only)
2. In QGC, check **Vehicle Setup → Firmware/Summary** to confirm the firmware version matches what you just built.
3. Confirm vehicle type is set correctly (Plane).

## Notes

- Parameter values are generally preserved across reflashes of the *same* board, but this isn't guaranteed across major version changes. Export parameters via QGC (**Save/Export Parameters**) before any risky reflash as a backup.
- A fresh/different Pixhawk board will come up with the firmware's compiled-in defaults, not whatever values were previously set on another board.