# Floodlight SDN OpenFlow Controller

* official page: http://www.projectfloodlight.org
* github: https://github.com/floodlight/floodlight
* velmi dobra dokumentacia : https://floodlight.atlassian.net/wiki/spaces/floodlightcontroller/overview

## GUI access: 
* url: http://<controller-ip>:8080/ui/index.html

## Virtual Machine
* meno: ```floodlight```
* heslo: ```floodlight```
* link na nasu virtualnu masinku: https://mega.nz/#F!YyJnnIRK!7YlUEyMpqUHRpnQtbyB1hg pod menom ```flood_mwga.ova```

## Floodlight
floodlight je ulozeny na ceste ```/home/floodlight/floodlight```<br>
keby chcel niekto sputit server s konzolu tak v adresary ```/home/floodlight/floodlight``` je treba zadat prikaz ```java -jar target/floodlight.jar``` <br> ak neexistuje .jar file treba spustit build prikazom ```ant```


## Eclipse
Eclipse je ulozeny na ceste ```/home/floodlight/eclipse``` a je mozne ho spustit z tohto adresara pomocou prikazu ```./eclipse```<br>
workspace sa nachadza na ceste ```/home/floodlight/workspace```<br>
z eclipse je taktiez mozne spustit server<br>
Main trieda je ```net.floodlightcontroller.core.Main```

## Wireshark
keby niekto potreboval je tu nainstalovany aj wireshark, staci ho spustit prikazom z konzoly ```wireshark```

## OpenFlow custom messages
* vlastna custom message = Experimenter OpenFlow message. Schema spravy 
[OpenFlow 1.4 Experimenter](http://flowgrammable.org/sdn/openflow/message-layer/vendorexperiment/#tab_ofp_1_4)
* [tutorial](https://floodlight.atlassian.net/wiki/spaces/floodlightcontroller/pages/22380593/How+to+Add+an+OpenFlow+Experimenter+Extension#HowtoAddanOpenFlowExperimenterExtension-AddinganExperimenterExtension)
implementacie custom openflow message vo Floodlighte
* Floodlight na vytvorenie vlastnych open flow sprav pouziva [OpenFlowJ-Loxi](https://github.com/floodlight/loxigen/wiki/OpenFlowJ-Loxi) kniznicu 


