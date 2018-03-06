# Structure of OpenFlow Experimenter messages
```
+---------+-------------------+------------+--------------------+-------------+
| Message | Experimenter type | Payload    | The direction of   | Description |
| name    | – ID meg type     | parameters | sending the report |             |
+---------+-------------------+------------+--------------------+-------------+
```
```
+---------------+------------+------------------+-------------------+-----------------+
| Configuration | 0x00000000 | Channel = 1B     | SDN controller -> | Configure       |
| message       |            | Length_SSID = 1B | WTP               | settings to WTP |
|               |            | SSID = ??B       |                   |                 |
+---------------+------------+------------------+-------------------+-----------------+
```
```
+-------------------+------------+--------------+------------+---------------------+
| Probe information | 0x00000001 | MAC_STA = 6B | WTP -> SDN | Receipt Information |
| message           |            |              | controller | Receive requests    |
|                   |            |              |            | with the same SSID  |
+-------------------+------------+--------------+------------+---------------------+
```
```
+-----------+------------+------------------+------------+--------------------+
|Assocation | 0x00000002 | MAC_STA = 6B     | WTP -> SDN | Associated station |
|information|            | STATUS_CODE = 2B | controller | information        |
|message    |            |                  |            |                    |
+-----------+------------+------------------+------------+--------------------+
```
```
+---------+------------+-----------------+----------------+-------------------------------+
| Add VAP | 0x00000004 | BSSID = 6B      | SDN controller | Adding a VAP context to WTP.  |
| context |            | MAC_STA = 6B    | -> WTP         | However, the IP address may   |
|         |            | IP_STA = 4B     |                | or may not be known depending |
|         |            | SSID_length= 1B |                | on whether it is the initial  |
|         |            | SSID = Variable |                | addition of the VAP context   |
|         |            | Length          |                | or the transition of the      |
|         |            |                 |                | station to other WTPs. When   |
|         |            |                 |                | first added, the IP address   |
|         |            |                 |                |            has a zero value.  |
+---------+------------+-----------------+----------------+-------------------------------+
```
```
+------------+------------+---------------+----------------+------------------+
| Remove VAP | 0x00000005 |  BSSID = 6B   | SDN controller | Removing the VAP |
| context    |            |  MAC_STA = 6B | -> WTP         | context from WTP |
+------------+------------+---------------+----------------+------------------+
```