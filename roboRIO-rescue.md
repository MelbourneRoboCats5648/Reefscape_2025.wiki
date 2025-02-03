# Rescuing roboRIO from unresponsive/inoperable state

After prolonged usage, the roboRIO may become unresponsive and unusable, and requires a complete wipe and reimage of the firmware and OS. This might be caused by logs or old code filling up the internal memory.

## Symptoms

* Robot code cannot be deployed (`SSH_FX_FAILURE` error) and run.
* Web interface (http://10.56.48.2) cannot be accessed; however, the roboRIO can be pinged from the command prompt using `ping 10.56.48.2`.
* Attempting to reimage the roboRIO using the `Format target` option fails with the message `NI System Configuration: Cannot open file or folder.`. Similarly, the roboRIO's firmware cannot be upgraded from the roboRIO Imaging Tool.
* These symptoms persist even when the roboRIO is connected via USB (note that in this case the IP address `172.22.11.2` is to be used instead).

## Solution

The roboRIO must be wiped clean, and then have its firmware and OS image reinstalled. While the latter is relatively straightforward (using the roboRIO Imaging Tool), the former is slightly more involved.

### Wiping the roboRIO

1. **Get the roboRIO into Safe Mode:** Supply power to the roboRIO, then hold the RESET button (first button from the left, on the bottom left side of the module's front) until the STATUS light on the module lights up (should take ~5 seconds). Afterwards, release the button, and wait until the light blinks orange in groups of 3 (i.e. 3 fast blinks followed by a longer period of no lights). *See https://docs.wpilib.org/en/stable/docs/software/roborio-info/recovering-a-roborio-using-safe-mode.html for images.*
2. **Access the roboRIO via SSH:** Connect to the roboRIO via USB (recommended), then run `ssh admin@172.22.11.2` from a command prompt. `ssh` is present by default on macOS and most Linux distributions, as well as Windows 10 and later; however, if it does not exist on Windows, PuTTY can be used instead (host IP address set to `172.22.11.2`, then use `admin` as the username). The `admin` account should not have a password (press Enter if it's prompted). **Verify that `(safemode)` appears before the roboRIO's command prompt!**
3. **Wipe the roboRIO:** Run this command from the roboRIO prompt: `nisystemformat -f -t ubifs && nisystemformat -f -t ubifs -c && reboot`. The roboRIO should reboot automatically at the end.

**NOTE:** While it is highly recommended to connect to the roboRIO via USB, it might also be possible to connect to it via Ethernet or WiFi (untested, and potentially less reliable). If you opt to connect via Ethernet or WiFi, make sure that the IP address is `10.56.48.2` instead of `172.22.11.2`.

Afterwards, the roboRIO should automatically boot back into Safe Mode (flashing STATUS light), as there would be no OS installed on it. We can proceed with the following steps.

### Completely reimaging the roboRIO

Following https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/imaging-your-roborio.html:
1. Update the roboRIO's firmware, and
2. Reformat the roboRIO with the latest image.
After this is completed, reboot the roboRIO (by powering it off and on again), and verify that robot code can be deployed again.