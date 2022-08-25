This page describes some common issues that you may encounter while using LDN, along with the solution. If your problem is still not solved, feel free to create an issue on github.

**1. PermissionError: [Errno 1] Operation not permitted**

LDN requires low-level access to your WLAN hardware. Run your scripts as root: `sudo -E python3 script.py`.

**2. ModuleNotFoundError: No module named 'ldn'**

Check if you installed the LDN package correctly. If you run your scripts as root, you must either install the package system-wide (run pip as root), or pass the -E flag to sudo: `sudo -E python3 script.py`.

**3. OSError: [Errno 16] Device or resource busy**

Something is occupying your WLAN hardware. Try disabling the network-manager service: `sudo service network-manager stop`.

**4. OSError: [Errno 95] Operation not supported**

Your WLAN driver doesn't support a required feature. Check if your driver supports monitor mode, station mode (if you want to join a network) and AP mode (if you want to host a network). If not, see if you can find a better driver or buy a different wireless card.

**5. trio.TooSlowError**

This package uses monitor mode to receive action frames from the host. This means that, if you want to join a network, that your hardware must be able to operate in monitor mode and station mode at the same time. Many chips do not support this however.

If you can figure out a way to receive action frames on Linux without monitor mode, please let me know.

For now, the solution is to attach a second wireless card to your computer through USB. That is why this package allows you to specify different PHYs for monitor and station mode.