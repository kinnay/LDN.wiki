This page describes some common issues that you may encounter while using LDN, along with the solution. If your problem is still not solved, feel free to create an issue on github.

**1. PermissionError: [Errno 1] Operation not permitted**

LDN requires low-level access to your WLAN hardware. Run your scripts as root: `sudo -E python3 script.py`.

Alternatively, start your script with `cap_net_admin` and `cap_net_raw`.

**2. ModuleNotFoundError: No module named 'ldn'**

Check if you installed the LDN package correctly. If you run your scripts as root, you must either install the package system-wide (run pip as root), or pass the -E flag to sudo: `sudo -E python3 script.py`.

**3. OSError: [Errno 16] Device or resource busy**

Something is occupying your WLAN hardware. Try disabling the NetworkManager service: `sudo service NetworkManager stop`.

**4. [Errno 76] Name not unique on network**

Try disabling the NetworkManager service: `sudo service NetworkManager stop`.

**5. OSError: [Errno 23] Too many open files in system**

The interface name that you are trying to use already exists. If your script failed to shut down properly it may not have removed the interfaces that it created. Try running `sudo iw ldn del` and `sudo iw ldn-ack del`. Alternatively, specify a different `ifname` (see docs).

**6. ConnectionError: Failed to obtain IP address after joining network (timeout)**

The host of the network broadcasts an action frame every 100 milliseconds to provide updates about the network. Unfortunately, some WLAN drivers discard action frames that are sent to the broadcast address after joining a network. This affects the `iwlwifi` driver and possibly others.

According to experiments, MediaTek and Realtek drivers work the best. The `mt7921e` driver is known to work.

You can check which driver is being used by running `ethtool -i <interface name>`.