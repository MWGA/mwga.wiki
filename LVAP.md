Struktura
* IP adresa (IP adresa stanice)
* MAC adresa (MAC adresa stanice)
* BSSID (MAC adresa access pointu)
* SSID (Nazov siete, zdruzuje viac BSSID)
* WTP (iba pre controller - aby sa vedelo ktoremu AP tento LVAP patri)

Tato struktura by mala byt dostupna pre wifi-interface a OVS.

Otazka kam ho pridat do akeho modulu. OVS alebo wifi-interface.
Prichod 802.11 presunut do OVS aj s hlavickami type, subtype.
LVAP na controler priradene WTP1 ID ku BSSID aby sa 
