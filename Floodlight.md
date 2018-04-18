# Floodlight SDN OpenFlow Controller

* official page: http://www.projectfloodlight.org
* github: https://github.com/floodlight/floodlight
* velmi dobra dokumentacia : https://floodlight.atlassian.net/wiki/spaces/floodlightcontroller/overview
## Example how to add floodlight flow
* url: https://floodlight.atlassian.net/wiki/spaces/floodlightcontroller/pages/1343518/Static+Entry+Pusher+API

## GUI access: 
* url: http://<controller-ip>:8080/ui/index.html

## How to build
```bash
> git clone https://github.com/MWGA/floodlight
> cd floodlight

# without tests
> mvn -Dmaven.test.skip=true install 

# Run
> java -jar target/floodlight.jar
```


Verify: 
```bash
> sudo lsof -PiTCP -sTCP:LISTEN
# you shoud see something like:
java    9953 root   12u  IPv4 2223400      0t0  TCP *:4567 (LISTEN)  <- this is default spark port
java    9953 root   42u  IPv4 2223413      0t0  TCP *:6642 (LISTEN)
java    9953 root   94u  IPv4 2223431      0t0  TCP *:6653 (LISTEN)
java    9953 root  147u  IPv4 2223072      0t0  TCP *:4242 (LISTEN)
java    9953 root  154u  IPv4 2224246      0t0  TCP *:8080 (LISTEN)

> curl http://localhost:4567/hello
Hello World

```
## Virtual Machine
* meno: ```floodlight```
* heslo: ```floodlight```
* link na nasu virtualnu masinku: https://mega.nz/#F!YyJnnIRK!7YlUEyMpqUHRpnQtbyB1hg pod menom ```flood_mwga.ova```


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
### Loxigen vlastna experimenter sprava
1. naklonovat loxigen repozitar
2. vytvorit novy subor so strukturou vlastnej openflow spravy, ktoru chceme pridat a ulozit ho v priecinku loxigen/openflow_input

/* 
custom experimenter 
 */
#version 5
  
struct fiit_custom_experimenter: of_experimenter {
    uint8_t version;
    uint8_t type == 4;
    uint16_t length;
    uint32_t xid;
    uint32_t experimenter == 0x0001;
    uint32_t subtype;
    of_octets_t data;
};

* V tomto pripade nie su zadefinovane ziadne nove premenne v strukture
* Struktura je prebrana z preddefinovanej of_experimenter struktury
* version je implicitne nastavana pre vsetky struktury v subore na 5, co znamena ze ide openflow verziu 1.4
* premenna experimneter bola inicializovana na hodnotu 1, co predstavuje jej experimenter ID

3. Spustit v console v loxigen priecinku **make** 
4. Ak predchadzajuci krok zbehol bez errorov tak priakzom **make package-java** vygeneruje java baliky pre floodlight do priecinka loxigen/loxi_output/openflowj/target 
* openflowj-3.3.0-SNAPSHOT.jar
* openflowj-3.3.0-SNAPSHOT-javadoc.jar
* openflowj-3.3.0-SNAPSHOT-sources.jar
* openflowj-3.3.0-SNAPSHOT-tests.jar,
)
5. priecinky je potrebne skopirovat do floodlight/lib, mali by tam byt uz rovnake baliky ale s verziou 2.0.0 preto je potrebne v projekte zmenit vo floodlighte v pom.xml verziu <artifactId>openflowj</artifactId> na <version>3.3.0-SNAPSHOT</version>






