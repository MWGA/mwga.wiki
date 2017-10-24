Welcome to the mwga wiki!<br>
[Dropbox-structure](https://github.com/MWGA/mwga/wiki/Dropbox-structure)<br>
[Floodlight](https://github.com/MWGA/mwga/wiki/Floodlight)<br>
[Git basic](https://github.com/MWGA/mwga/wiki/Git-Basics)<br>
[GitHub Repos](https://github.com/MWGA/mwga/wiki/GitHub-Repos)<br>
[Dropbox-structure](https://github.com/MWGA/mwga/wiki/SCRUM-Workflow)<br>
[Travis CI Builds](https://github.com/MWGA/mwga/wiki/Travis-CI-Builds)<br>
<br>
**Vedúci tímu:** ```Ing. Rastislav Bencel```<br>
**Užitočné predmety:** ```Komunikačné služby a siete, Distribúcia obsahu v internete```<br>
**Povinné technológie:** ```OpenvSwitch, OpenFlow, C, C++, Unix,WiFi, LAN, WAN```<br>
**Odporúčané technológie:** ```Mininet-WiFi, Ryu```<br><br>
**Cieľ projektu:**<br>
Základom tohto projektu je rozšíriť existujúce softvérovo riadené siete SDN o WiFi
štandard. Pre dané rozšírenie je potrebné vytvoriť návrh architektúry podľa konceptu
SDN, v ktorom je potrebné definovať funkcionality jednotlivých komponentov a tiež 
rozšírenie OpenFlow protokolu, aby spĺňal existujúci špecifikáciu. Okrem vytvorenia
návrhu je cieľom aj implementácia architektúry, ktorá tiež slúži ako jej overenie.<br><br>

**Softvérovo riadené siete** (SDN – Software-Defined Networking) prinášajú centralizovaný
pohľad na počítačovú sieť oproti tradičnému distribuovanému prístupu, čo pre bezdrôtové
siete predstavuje ich lepšie manažovanie a optimalizovanie využívania ich prostriedkov.
SDN však v súčasnosti neobsahujú priamu podporu bezdrôtových sieti. V súčasnosti
existuje viacero bezdrôtových sieti (3G, LTE, rôzne senzorové siete, Bluetooth, WiFi ....), no
v rámci projektu sa zameriame na WiFi štandard a to pre podnikové (WiFi enterprise) siete,
ktoré sú charakteristické veľkým počtom uzlov.<br>
V súčasnosti existujú riešenia, ktoré prinášajú podporu WiFi štandardu. Tieto riešenia
vytvárajú nové riadiace protokoly už k existujúcim riadiacim protokolom (napr. OpenFlow),
čo nepredstavuje čisté architektonické riešenie.<br>
Cieľom projektu je prinesenie WiFi štandardu do SDN, so zameraním sa na zachovanie
konceptu SDN a čistotu riešenia po architektonickej stránke. Projekt pozostáva v návrhu
architektúry vychádzajúcej z princípu SDN (definovanie WiFi funkcionality pre jednotlivé uzly
siete) a v následnej modifikácií existujúceho protokolu OpenFlow pre zabezpečenie
funkcionality architektúry. Okrem vytvorenia dobre popísanej architektúry je cieľom aj jej
implementácia, ktorá bude tvoriť odrazový mostík pre ďalšiu výskumnú činnosť.

