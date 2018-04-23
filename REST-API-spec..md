# REST API SPECS for Python LVAP context
### `POST /lvap`
```json
{
  "ip": "192.168.0.1",
  "mac": "ff:ff:ff:ff:ff:f2",
  "bssid": "ff:ff:ff:ff:ff:ff",
  "ssid": "paradne ssid",
  "wtp": "myComdsaap"
}
```
Returns 200 OK
```json
{
  "ip": "192.168.0.1",
  "mac": "ff:ff:ff:ff:ff:f2",
  "bssid": "ff:ff:ff:ff:ff:ff",
  "ssid": "paradne ssid",
  "wtp": "myComdsaap"
}
```

### `GET /lvap`
```json
{
}
```
Returns 200 OK
```json
{
  "lvap_context": 
  "{ 
    'ip':192.168.0.1,
    'mac': ff:ff:ff:ff:ff:ff,
    'bssid':ff:ff:ff:ff:ff:ff,
    'ssid':paradne ssid,
    'wtp':myComdsaap
  }",
  "{ 
    'ip':192.168.0.1,
    'mac': ff:ff:ff:ff:ff:f1,
    'bssid':ff:ff:ff:ff:ff:ff,
    'ssid':paradne ssid,
    'wtp':myComdsaap
  }"
}
```


### `DELETE /lvap`
```json
{
  "mac": "ff:ff:ff:ff:ff:ff",
}
```
Returns 200 OK
```json
{
  "lvap_context": "{ 
    'ip':192.168.0.1,
    'mac': ff:ff:ff:ff:ff:f1,
    'bssid':ff:ff:ff:ff:ff:ff,
    'ssid':paradne ssid,
    'wtp':myComdsaap
  }"
}
```

# REST API SPECS for Spark

### `POST /lvap`
```json
{
  "mac": "11:11:11:11:11:11"
}
```
Returns 200 OK
```json
{
  "mac": "11:11:11:11:11:11",
  "bssid": "<new generated bssid>",
  "ssid": "<ssid?>",
  "ip": "",
  "wtp": ""
}
```

### `PUT /lvap`
```json
{
  "mac": "11:11:11:11:11:11",
  "ip": "<ip to add>"
}
```
Return 200 OK

### `DELETE /lvap`
```json
{
  "mac": "11:11:11:11:11:11"
}
```
Return 200 OK

### `POST /stats`
```json
{
  "stats":[ 
    {
     "mac": "11:11:11:11:11:11",
     "signal": "<signal>"
    }, 
    {
     "mac": "22:22:22:22:22:22",
     "signal": "<signal>"
    }
  ]
}
```
Return 200 OK
---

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
+---------+------------+-----------------+----------------+-----------------------------+
| Add VAP | 0x00000004 | BSSID = 6B      | SDN controller | Adding a VAP context to WTP.|
| context |            | MAC_STA = 6B    | -> WTP         | The IP address may not be   |
|         |            | IP_STA = 4B     |                | known depending on whether  |
|         |            | SSID_length= 1B |                | it is primarily to add a VAP|
|         |            | SSID = Variable |                | context or to move a station|
|         |            | Length          |                | to another WTP. When first  |
|         |            |                 |                | added, the  IP address has  |
|         |            |                 |                | a zero value.               |
+---------+------------+-----------------+----------------+-----------------------------+
```
```
+------------+------------+---------------+----------------+------------------+
| Remove VAP | 0x00000005 |  BSSID = 6B   | SDN controller | Removing the VAP |
| context    |            |  MAC_STA = 6B | -> WTP         | context from WTP |
+------------+------------+---------------+----------------+------------------+
```
# Loxigen OpenFlow experimenter messages 

### Add Vap Context msg
```
#version 5 

struct of_add_vap_context_msg : of_mwga_header {
    uint8_t version;
    uint8_t type == 4;
    uint16_t length;
    uint32_t xid;
    uint32_t experimenter == 0x0005;
    uint32_t subtype == 4;
    uint64_t BSSID;
    uint64_t MAC_STA;
    uint32_t IP_STA;
    uint8_t Length_SSID;
    uint128_t SSID;
};
```
### Association Information msg
```
#version 5

struct of_association_information_msg : of_mwga_header {
    uint8_t version;
    uint8_t type == 4;
    uint16_t length;
    uint32_t xid;
    uint32_t experimenter == 0x0005;
    uint32_t subtype == 2;
    uint64_t MAC_STA;
    uint16_t STATUS_CODE;
};
```
### Configuration msg
```
#version 5

struct of_configuration_msg : of_mwga_header {
    uint8_t version;
    uint8_t type == 4;
    uint16_t length;
    uint32_t xid;
    uint32_t experimenter == 0x0005;
    uint32_t subtype == 0;
    uint8_t Channel;
    uint8_t Length_SSID;
    uint64_t SSID;
};
```
### Probe Information msg
```
#version 5

struct of_probe_information_msg : of_mwga_header {
    uint8_t version;
    uint8_t type == 4;
    uint16_t length;
    uint32_t xid;
    uint32_t experimenter == 0x0005;
    uint32_t subtype == 1;
    uint64_t MAC_STA;
};
```
### Remove Vap Context msg
```
#version 5

struct of_remove_vap_context_msg : of_mwga_header {
    uint8_t version;
    uint8_t type == 4;
    uint16_t length;
    uint32_t xid;
    uint32_t experimenter == 0x0005;
    uint32_t subtype == 5;
    uint64_t BSSID ;
    uint64_t MAC_STA;
};
```
### MWGA header and action struct
```
#version 5

struct of_mwga_header : of_experimenter {
    uint8_t version;
    uint8_t type == 4;
    uint16_t length;
    uint32_t xid;
    uint32_t experimenter == 0x0005;
    uint32_t subtype == ?;
};

struct of_action_mwga : of_action_experimenter {
    uint16_t type == 65535;
    uint16_t len;
    uint32_t experimenter == 0x0005;
    uint16_t subtype == ?;
    pad(20);

};
```