# WiFi interface Monitor mode Tutorial

_NOTE: Works only on Linux/OSX. Not MS Windows!_

1. Connect Wifi adapter.
2. Start console -> `ifconfig -a` to see, if interface is connected.
3. Console -> `iwconfig` to see, if WiFi adapter is in **Mode:Managed**.
4. Console -> `sudo ifconfig wlan_name down`.
5. Console -> `sudo iwconfig wlan_name mode monitor`.
6. Console -> `iwconfig` to check, if WiFi adapter is in **Mode:Monitor**.

OR

Another way: https://sandilands.info/sgordon/capturing-wifi-in-monitor-mode-with-iw