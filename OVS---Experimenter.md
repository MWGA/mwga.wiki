### Z DP - Kristian Kostal

material: https://github.com/openvswitch/ovs/blob/c431227e33503421d3412bd33415750b6010730d/Documentation/faq/contributing.rst

1.1.1      Pridanie experimenter rozšírení do open vSwitch

Pri pridávaní OpenFlow experimenter správ do agenta je potrebné zadefinovať tieto nové správy enum ofpraw a enum ofptype v lib/ofp-msgs.h podľa existujúceho vzoru. Môžeme sa pozrieť na takéto zadefinovanie v Tabuľka 7. Aj komentár je presne daná štruktúra. Táto konkrétna správa hovorí: definujem novú správu typu ONFT: Open Networking Foundation extension message (je to typ OFPT_VENDOR = 4 popísaný v návrhu), ktorá má platiť pre protokol OpenFlow verzie 1.3 a vyššie, ID tejto správy bude 100 a za tradičnou štruktúrou hlavičky OpenFlow bude nasledovať 8 bitová časť uint. Potom znova skompilujeme open vSwitch a opravíme všetky nové upozornenia a implementujeme podľa potreby nové funkcie pre novú správu. Ďalej treba pridať správu o rozšírení experimentera pre výrobcu, ktorý zatiaľ nemá žiadne vlastné správy. To je náš prípad, kedy sme si zadefinovali nové správy a aj novú štruktúru, kde do inwifi method zabaľujeme všetky riadiace Odin-inwifi správy. Upravíme build-aux/extract-ofp-msgs , kde podľa tam viditeľnej štruktúry pridáme správu.
Tabuľka 7 Ukážka kódu - nová správa v Open vSwitch
```
/* ONFT 1.3+ (100): uint8_t[8][]. */
    OFPRAW_ONFT_INWIFI_METHOD,
```
Ďalej v zložke include pridáme nový súbor inwifi-ext.h, kde v rámci enumerátora pridáme všetky typy našich správ podľa návrhu. V enumerátore ich stačí zaradom uviesť, tak ako majú ID a nič viac netreba pridávať, samotný enumerátor im pridelí číslo podľa poradia.
Následne naimportujeme tento novo vytvorený hlavičkový súbor do lib/flow.h pre pridanie nových členov do nášho poľa a tiež pridáme nové čísla enumerátora do enum mf_field_id v lib/meta-flow.h podľa existujúceho vzoru. Pre správne spracovanie správ zadefinujeme, čo sa má so správami stať, keď prídu. Takú podporu uvedieme v miniflow_extract() v lib/flow.c na extrahovanie nového poľa z paketu do štruktúry miniflow, s ktorou sa ďalej dá jednoducho pracovať v súboroch lib/ofp-parse.c a lib/ofp-print.c. V týchto dvoch súboroch zadefinujeme podľa jednotlivých typov správ, čo sa má s nimi stať. Či ďalej spracovávať ako napríklad ADD_LVAP alebo len preposlať do cieľa ako je QUERY_STATS.
Ak pridávame aj vlastné match pravidlá a chceme vygenerovať nové pole OXM tak tie definujeme v súbore lib/nx-match.c, podľa úplne rovnakej štruktúry ako v kapitole pre odin mastera (je dôležité, aby bola na oboch stranách OpenFlow riadenia rovnaká štruktúra pre match pravidlá) aby ste vygenerovali nové pole v OXM. 