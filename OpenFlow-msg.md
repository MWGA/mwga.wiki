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
+---------+------------+-----------------+----------------+------------------------------+
| Add VAP | 0x00000004 | BSSID = 6B      | SDN controller | |
| context |            | MAC_STA = 6B    | -> WTP         | |
|         |            | IP_STA = 4B     |                | |
|         |            | SSID_length= 1B |                | |
|         |            | SSID = Variable |                | |
|         |            | Length          |                | |
|         |            |                 |                | |
|         |            |                 |                | |
|         |            |                 |                | |
|         |            |                 |                | |
+---------+------------+-----------------+----------------+------------------------------+
```
Adding a VAP context to WTP. The IP address may not be known depending on whether it is primarily to add a VAP context or to move a station to another WTP. When first added, the IP address has a zero value.

```
+------------+------------+---------------+----------------+------------------+
| Remove VAP | 0x00000005 |  BSSID = 6B   | SDN controller | Removing the VAP |
| context    |            |  MAC_STA = 6B | -> WTP         | context from WTP |
+------------+------------+---------------+----------------+------------------+
```