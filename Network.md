# Configuration:
    [SERVERS]
    loginserver = "TestServer", "127.0.0.1", 2593
    gameserver = "TestServer", "127.0.0.1", 2595
    gameserver_index = 0
* loginserver: The IP,PORT where the client's initially connects, which provides them of the serverlists.
* gameserver: The IP,PORT where the client is redirected to play.
* gameserver_index: In case of having multiple gameservers, this setting tells Torus which IP belongs to the launched instance (If you don't need it, leave it at 0).


# Servers
* LoginServer: The LoginServer keeps listening for new connections and sends them the GameServer's list.
* GameServer: Each GameServer must have it's own save setup, while may share it's scripts with other servers in the same machine.

# Clients

# Packets

# Multithreading
