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

# Configuration
```
+------------------+-------------------+------------------+-------------------+-------------------+
|                  |                   |                  |                   |                   |
|                  |                   |   Channel = 1B   |       SDN         |                   |
|   Configuration  |   0x00000000      | Length_SSID = 1B |   controller->    |     Configure     |
|    message       |                   |     SSID = ??B   |        WTP        |  settings to WTP  |
|                  |                   |                  |                   |                   |
+------------------+-------------------+------------------+-------------------+-------------------+
```

# Probe information

```
+------------------+-------------------+------------------+-------------------+-------------------+
|                  |                   |                  |                   |                   |
|                  |                   |                  |                   |                   |
|   Nazov spravy   |  Experimeter type |     Payload      | Smer odoslania    |      Popis        |
|                  |  – ID typu správy |   - parametre    |     spravy        |                   |
|                  |                   |                  |                   |                   |
+------------------+-------------------+------------------+-------------------+-------------------+
```

# Assocation information

# Add VAP context

# Remove VAP context