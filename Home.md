Welcome to the reseauxM3103D wiki!

## Configuration PC

    ifconfig

Vérifier que l'interface disponible pour le réseau interne est **enp0s25** (pc bureau!!, à modifier sinon)

configurer cette interface pour la positionner dans le réseau interne: p.ex 10.10.10.0/24

    sudo ifconfig enp0s25 10.10.10.10 netmask 255.255.255.0


    #include <SPI.h>
    #include <Ethernet.h>

    // the media access control (ethernet hardware) address for the shield:
    byte mac[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };  
    //the IP address for the shield:
    byte ip[] = { 10, 10, 10, 177 };    
    // the router's gateway address:
    byte gateway[] = { 10, 10, 10, 1 };
    // the subnet:
    byte subnet[] = { 255, 255, 255, 0 };

    // telnet defaults to port 23
    EthernetServer server = EthernetServer(23);

    void setup()
    {
    // initialize the ethernet device
    Ethernet.begin(mac, ip, gateway, subnet);

    // start listening for clients
    server.begin();
    Serial.begin(9600);
    }

    void loop()
    {
    // if an incoming client connects, there will be bytes available to read:
    EthernetClient client = server.available();
    if (client == true) {
       // read bytes from the incoming client and write them back
       // to any clients connected to the server:
       server.write(client.read());
       Serial.write("connexion ");
       }
    }
-----

essai
