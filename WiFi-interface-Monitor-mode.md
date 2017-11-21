# WiFi interface Monitor mode Tutorial

_NOTE: Works only on Linux/OSX. Not MS Windows!_

1. Connect Wifi adapter.
2. Start console -> `ifconfig -a` to see, if interface is connected.
3. Console -> `iwconfig` to see, if WiFi adapter is in **Mode:Managed**.
4. Install aircrack-ng -> `sudo apt install aircrack-ng`.
5. Console -> `sudo airmon-ng` to see, if aircrack sees WiFi adapter.
6. Console -> `sudo airmon-ng start adapter_name_from_ifconfig` to start monitor mode.
7. Console -> `iwconfig` to see, if it created wlan0mon interface with **Mode:Monitor**.
9. Done.