# Struktura
* IP adresa (IP adresa stanice) - _int_
* MAC adresa (MAC adresa stanice) - _byte array_
* BSSID (MAC adresa access pointu) - _byte array_
* SSID (Nazov siete, zdruzuje viac BSSID) - `string`
* WTP (iba pre controller - aby sa vedelo ktoremu AP tento LVAP patri)

Tato struktura by mala byt dostupna pre wifi-interface a OVS.

Otazka kam ho pridat do akeho modulu. OVS alebo wifi-interface.
Prichod 802.11 presunut do OVS aj s hlavickami type, subtype.
LVAP na controler priradene WTP1 ID ku BSSID aby sa 

# Custom Messages Implemented using OF Experimenter

### `prbInfo`
Context: from WTF (OVS) to SDN 
When OVS receives ProbeRequest with ssid=MWGA, it will send a probe info message (prbInfo) to SDN Controller.


### `addLVAP`
Context: from SDN ctrl. to WTP
Upon receiving `prbInfo`, SDN Controller checks with the LVAP server and generates `addLVAP` message to OVS. 
OVS then informs 'wifi-interface' module via sockets (or something else) to spawn a real instance of LVAP.

### `rmLVAP`
Context: from SDN ctrl. to WTP


