# Structure of OpenFlow Experimenter messages
```
+--------------+-------------------+--------------+------------------+-------------+
|              |                   |              |                  |             |
|              |                   |              |                  |             |
| Message name | Experimenter type |   Payload    | The direction of | Description |
|              |  – ID meg type    | - parameters |    sending the   |             |
|              |                   |              |        report    |             |
+--------------+-------------------+--------------+------------------+-------------+
```
```
+-------------+------------+------------------+------------------+-----------------+
|             |            | Channel = 1B     | SDN controller-> |                 |
|Configuration| 0x00000000 | Length_SSID = 1B | WTP              | Configure       |
|  message    |            | SSID = ??B       |                  | settings to WTP |
+-------------+------------+------------------+------------------+-----------------+
```
```
+-----------+------------+--------------+------------+---------------------+
|  Probe    |            |              | WTP -> SDN | Receipt Information |
|information| 0x00000001 | MAC_STA = 6B | controller |   Receive requests  |
|  message  |            |              |            | with the same SSID  |
+-----------+------------+--------------+------------+---------------------+
```
```
+-----------+------------+------------------+------------+--------------------+
|Assocation |            | MAC_STA = 6B     | WTP -> SDN | Associated station |
|information| 0x00000002 | STATUS_CODE = 2B | controller | information        |
|message    |            |                  |            |                    |
+-----------+------------+------------------+------------+--------------------+
```
```
+---------+------------+-----------------+------------+-------------------------------+
|         |            | BSSID = 6B      |            | Adding a VAP context to WTP.  |
|         |            | MAC_STA = 6B    | SDN        | However, the IP address may   |
| Add VAP | 0x00000004 | IP_STA = 4B     | controller | or may not be known depending |
| context |            | SSID_length= 1B | -> WTP     | on whether it is the initial  |
|         |            | SSID = Variable |            | addition of the VAP context or|
|         |            | Length          |            | the transition of the station |
|         |            |                 |            | to other WTPs. When first     |
|         |            |                 |            | added, the IP address has a   |
|         |            |                 |            | zero value.                   |
+---------+------------+-----------------+------------+-------------------------------+
```
```
+------------+------------+---------------+----------------+------------------+
| Remove VAP | 0x00000005 |  BSSID = 6B   | SDN controller | Removing the VAP |
| context    |            |  MAC_STA = 6B | -> WTP         | context from WTP |
+------------+------------+---------------+----------------+------------------+
```