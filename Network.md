# Configuration:
## torus.ini
    [SERVERS]
    loginserver = "TestServer", "127.0.0.1", 2593
    gameserver = "TestServer", "127.0.0.1", 2595
    gameserver_index = 0
* loginserver: The IP,PORT where the client's initially connects, which provides them of the serverlists.
* gameserver: The IP,PORT where the client is redirected to play.
* gameserver_index: In case of having multiple gameservers, this setting tells Torus which IP belongs to the launched instance (If you don't need it, leave it at 0).


## Servers
* LoginServer: The LoginServer keeps listening for new connections and sends them the GameServer's list.
* GameServer: Each GameServer must have it's own save setup, while may share it's scripts with other servers in the same machine.

# Technical explanations
## Socket
* An object of this class is generated for each connection, this class servers as wrapper for OS specific handlers, aswell as receive from it's attached Client the PacketOuts to send and give the data received to PacketIn for later process.

## Client

## Packet
This class provides an interface for both [PacketIn](https://github.com/roberpot/torus/wiki/Network#packetin) and [PacketOut ](https://github.com/roberpot/torus/wiki/Network#packetout)with basic data such as the buffer.  
There's also a PacketFactory which is used in the Receive process to create the corresponding PacketIn, based on the buffer's first byte (ID).  
All Packets (In and Out) must be defined in packetlist.h, inside their related namespace and provide a "using" alias, example:  

    class Packet_0x00 : public PacketIn {  
    public:  
        virtual const uword_t length() override;
        virtual void process(Socket* s) override;
    };
    using CreateCharacter = Packet_0x00;

## PacketIn

## PacketOut

## Multithreading
