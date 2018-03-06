# Structure of OpenFlow Experimenter messages
```
+------------------+-------------------+------------------+-------------------+-------------------+
|                  |                   |                  |                   |                   |
|                  |                   |                  |                   |                   |
|   Message name   | Experimenter type |     Payload      | The direction of  |      Description  |
|                  |  – ID meg type    |   - parameters   |    sending the    |                   |
|                  |                   |                  |        report     |                   |
+------------------+-------------------+------------------+-------------------+-------------------+
```
```
+-------------+------------+------------------+-------------------+-------------------+
|             |            |                  |                   |                   |
|             |            |   Channel = 1B   |       SDN         |                   |
|Configuration| 0x00000000 | Length_SSID = 1B |   controller->    |     Configure     |
|  message    |            |     SSID = ??B   |        WTP        |  settings to WTP  |
|             |            |                  |                   |                   |
+-------------+------------+------------------+-------------------+-------------------+
```
```
+-----------+------------+------------------+----------------+---------------------+
|           |            |                  |                |                     |
|  Probe    |            |                  |       WTP ->   | Receipt Information |
|information| 0x00000001 |   MAC_STA = 6B   |       SDN      |   Receive requests  |
|  message  |            |                  |   controller   | with the same SSID  |
|           |            |                  |                |                     |
+-----------+------------+------------------+----------------+---------------------+
```
```
+-----------+------------+------------------+----------------+---------------------+
|           |            |                  |                |                     |
|Assocation |            |                  |       WTP ->   | Associated station  |
|information| 0x00000002 |   MAC_STA = 6B   |       SDN      |     information     |
|  message  |            |   STATUS_CODE =  |   controller   |                     |
|           |            |        2B        |                |                     |
+-----------+------------+------------------+----------------+---------------------+
```
```
+-----------+------------+------------------+--------------+-------------------------------+
|           |            |  BSSID = 6B      |              | Adding a VAP context to WTP.  |
|    ADD    |            |  MAC_STA = 6B    |     SDN      | However, the IP address may   |
|    VAP    | 0x00000004 |  IP_STA = 4B     |  controller  | or may not be known depending |
|  context  |            | SSID_length= 1B  |    -> WTP    | on whether it is the initial  |
|           |            | SSID = Variable  |              | addition of the VAP context or|
|           |            |     Length       |              | the transition of the station |
|           |            |                  |              | to other WTPs. When first     |
|           |            |                  |              | added, the IP address has a   |
|           |            |                  |              | zero value.                   |
+-----------+------------+------------------+--------------+-------------------------------+
```
```
+-----------+------------+------------------+----------+-------------------+
|  Remove   |            |  BSSID = 6B   |    SDN      | Removing the VAP  |
|    VAP    | 0x00000005 |  MAC_STA = 6B |  controller | context from WTP  |
|  context  |            |               |    -> WTP   |                   |
+-----------+------------+---------------+-------------+-------------------+
```