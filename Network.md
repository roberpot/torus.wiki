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
An object of this class is generated for each connection, this class servers as wrapper for OS specific handlers, aswell as storefrom it's attached [Client](https://github.com/roberpot/torus/wiki/Network#client) the [PacketOut](https://github.com/roberpot/torus/wiki/Network#packetout) for asynchronous sending and give the data received to [PacketIn](https://github.com/roberpot/torus/wiki/Network#packetin) for later process.

## Client
This class acts as an intermediate between the client and the server, while receiving prepared events (from PacketIn_*), processing any requests from the client and preparing the PacketOuts to send.
The main features of this middlepoint is that it has a pointer to the [Socket](https://github.com/roberpot/torus/wiki/Network#socket) and another one to the [Account]() attached (which also provides a pointer to the [Char]() that is currently in the world), providing an easy way to move the information.

## Packet
This class provides an interface for both [PacketIn](https://github.com/roberpot/torus/wiki/Network#packetin) and [PacketOut ](https://github.com/roberpot/torus/wiki/Network#packetout)with basic data such as the buffer.  
All Packets (In and Out) must be defined in packetlist.h, inside their related namespace and provide a "using" alias, example:  

    class Packet_0x00 : public PacketIn {  
    public:  
        virtual const uword_t length() override;
        virtual void process(Socket* s) override;
    };
    using CreateCharacter = Packet_0x00;

## PacketIn
This class is an interface for each PacketIn specific class, but also provides some functionality like the parsing the data from the os recv() in the Receive method, which is delegated to do some additional work like split the received data when more than one packet is received at once, process seeds, create the specific Packet with the [PacketFactory](https://github.com/roberpot/torus/wiki/Network#packetfactory)...

### Declaration

    class Packet_0x00 : public PacketIn {
    public:
        virtual const uword_t length() override;
        virtual void process(Socket* s) override;
    };
The length method must return the number of bytes this packet has*.
The process method is the one processing the buffer's data and forcing the [Client](https://github.com/roberpot/torus/wiki/Network#client) attached to do the action required by this packet.
*Some packets as the 0xBF doesn't have a fixed number of bytes, in this case the return for that packet's length is different, also this packet would need an additional line in it's declaration for the constructor, example:

    class Packet_0x03 : public PacketIn {
    public:
        virtual const uword_t length() override;
        virtual void process(Socket* s) override;
        Packet_0x03() : PacketIn(true) {}
    };
The true inside the PacketIn constructor means that this packet has a dynamic length, and for the length, the definition can be seen bellow.

### Definition
This is an example for a packet with a fixed length.
    namespace Packets {
    namespace In {

    const uword_t Packet_0x02::length() {
        return 7;
    }

    void Packet_0x02::process(Socket* s) {
        ADDTOCALLSTACK();
        t_byte dir = read_byte();
        t_ubyte sequence = read_ubyte();
        udword_t fast_walk_key = read_udword();
        s->get_client()->event_walk(dir, sequence, fast_walk_key);
    }

    }
    }

This is an example for a packet with dynamic length:
    namespace Packets
    {
    namespace In
    {

    const uword_t Packet_0x03::length() {
        return _current_buffer_length;
    }

    void Packet_0x03::process(Socket* s) {
        ADDTOCALLSTACK();
        TalkMode talk_mode = TalkMode(read_byte());
        uword_t color = read_uword();
        Font font = Font(read_word());
        std::string text = read_string(get_remaining_length());
        s->get_client()->event_talk_ascii(talk_mode, color, font, text);
    }

    }
    }

The only difference between both's definitions is that the one with dynamic length must return "_current_buffer_length" in the length().

### PacketFactory
For each chunk of data received, the first byte is read to identify which packet the data (may) belong to, example:

    PacketIn* packet_factory(udword_t id) {
        ADDTOCALLSTACK();
        PacketIn * p = nullptr;
        switch (t_ubyte(id)) {
            case 0x00:
                p = new CreateCharacter();
                break;
        return p
    } 

## PacketOut
### Declaration
For Packets with fixed length:

    class Packet_0x8c : public PacketOut {
    public:
        void set_data(Socket* s, word_t server_index);
        Packet_0x8c() : PacketOut(0x8c) {};
    };

For Packets with dynamic length:

    class Packet_0xa8 : public PacketOut {
    public:
        void set_data(Socket *s);
        Packet_0xa8() : PacketOut(0xa8, true) {};
    };

For PackeOut there are not forced virtuals, the set_data() should be used for coherence when the packet has any data, but it's parameters can vary.
The constructor must be called within the declaration, it must pass to PacketOut this Packet's ID.

### Usage
To send a packet there are a few requirements, but following the next rule will make it easy: All packets being send must be send from PacketOut::send() since this method is writing the packet's length when required.
There will be mostly two situations from which packets are sent:
* From another Packet, like the PacketPing, which generates the response within the request [see here](https://github.com/roberpot/torus/wiki/Network#packetinsend)
* From the [Client](https://github.com/roberpot/torus/wiki/Network#client) class, which already has a send() method [see here](https://github.com/roberpot/torus/wiki/Network#clientsend)

In both cases the PacketOut::send(Socket *s) method is called, doing internally all the code related.

In any case, a Packet should never be sent directly from the [Socket](https://github.com/roberpot/torus/wiki/Network#socket) class

#### PacketIn::send

    void Packet_0x73::process(Socket* s) {
        ADDTOCALLSTACK();
        PingResponse* response = new PingResponse();
        response->set_data(1);
        response->send(s);
    }

#### Client::send

    MovementAccept* packet_movement_accept = new MovementAccept();
    packet_movement_accept->set_data(seq, fast_walk_key);
    send(packet_movement_accept);

## Multithreading
