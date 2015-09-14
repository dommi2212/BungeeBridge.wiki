| Packetname                 | Version added | Returned                           | Constructor(s)                                                                               | Description                                                                                                                                                                  |
|----------------------------|---------------|------------------------------------|----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PacketChat                 | 1.6.0         | _Nothing_                          | PacketChat(UUID uuid, String message)                                                        | Packet used to chat a message or send a command as a player.                                                                                                                 |
| PacketConnectPlayer        | 1.0.0         | ConnectResult result               | PacketConnectPlayer(UUID uuid, String server)                                                | Packet used to connect a player to a server.                                                                                                                                 |
| PacketCustom               | 1.2.0         | _Answer of your Bungeecord-Plugin_ | PacketCustom(String channel, Object subject)                                                 | Packet used to send custom Subjects & Data. **Please have a look on the PacketCustom-Tutorial!**                                                                             |
| PacketFireEvent            | 1.6.0         | _Nothing_                          | PacketFireEvent(WrappedEvent event)                                                          | Packet used to fire an event on BungeeCord. **Please have a look on the Event-API-Tutorial!**                                                                                |
| PacketGetMOTDServer        | 1.1.0         | _Nothing_                          | PacketGetMOTDServer(String bungeename)                                                       | Packet used to get the MOTD of a server.                                                                                                                                     |
| PacketGetOnlineCountGlobal | 1.0.0         | int onlinecount                    | PacketGetOnlineCountGlobal()                                                                 | Packet used to get the playercount on the network.                                                                                                                           |
| PacketGetOnlineCountServer | 1.0.0         | int onlinecount                    | PacketGetOnlineCountServer(String bungeename)                                                | Packet used to get the playercount on a server.                                                                                                                              |
| PacketGetPlayerIP          | 1.0.0         | InetSocketAddress address          | PacketGetPlayerIP(UUID uuid)                                                                 | Packet used to get a player's IP.                                                                                                                                            |
| PacketGetPlayerName        | 1.0.0         | String name                        | PacketGetPlayerName(UUID uuid)                                                               | Packet used to get a player's name.                                                                                                                                          |
| PacketGetPlayersGlobal     | 1.0.0         | List (UUID) uuids                  | PacketGetPlayersGlobal()                                                                     | Packet used to resolve the uuid of all players.                                                                                                                              |
| PacketGetPlayersServer     | 1.0.0         | List (UUID) uuids                  | PacketGetPlayersServer(String server)                                                        | Packet used to resolve the uuid of all players on a server.                                                                                                                  |
| PacketGetPlayerUUID        | 1.0.0         | UUID uuid                          | PacketGetPlayerUUID(String name)                                                             | Packet used to get a player's uuid by their name.                                                                                                                            |
| PacketGetServerByPlayer    | 1.2.0         | String bungeename                  | PacketGetServerByPlayer(UUID uuid)                                                           | Packet used to get name of a player's server.                                                                                                                                |
|                            |               | _Nothing_                          |                                                                                              |                                                                                                                                                                              |
|                            |               | _Nothing_                          |                                                                                              |                                                                                                                                                                              |
|                            |               | _Nothing_                          |                                                                                              |                                                                                                                                                                              |
|                            |               | _Nothing_                          |                                                                                              |                                                                                                                                                                              |
| PacketTellRaw              | 1.6.2         | _Nothing_                          | new PacketTellraw(UUID uuid, String jsonString);                                             | Packet used to send a JSON- or "Tellraw"-Message to a player. A JSON-String can be obtained easily by using ComponentSerializer#toString(BaseComponent) of Spigot's ChatAPI. |
| PacketWriteConsole         | 1.0.0         | _Nothing_                          | new PacketWriteConsole(String message); new PacketWriteConsole(String message, Level level); | Packet used to write a message to the console.                                                                                                                               |







[SPOILER="PacketGetServerByPlayer"]
Since: 1.2.0
Description: Packet used to get name of a player's server.
Returns: String bungeename
Constructor(s): new PacketGetServerByPlayer(UUID uuid);
[/SPOILER]
[SPOILER="PacketGetServerIP"]
Since: 1.0.0
Description: Packet used to get the IP of a server
Returns: InetSocketAddress address
Constructor(s): new PacketGetServerIP(String server);
[/SPOILER]
[SPOILER="PacketGetServers"]
Since: 1.0.0
Description: Packet used to get the names of all servers.
Returns: List<String> servers
Constructor(s): new PacketGetServers();
[/SPOILER]
[SPOILER="PacketGetSlotsServer"]
Since: 1.5.1
Description: Packet used to get the slots of a server.
Returns: int slots
Constructor(s): new PacketGetSlotsServer(String bungeename);
[/SPOILER]
[SPOILER="PacketIsPlayerOnline"]
Since: 1.0.0
Description: Packet used to check if a player is online.
Returns: IsOnlineResult result
Constructor(s): new PacketIsPlayerOnline(UUID uuid);
                             new PacketIsPlayerOnline(String name);
[/SPOILER]
[SPOILER="PacketIsServerOnline"]
Since: 1.2.0
Description: Packet used to check if a server is online/responds.
Returns: boolean result
Constructor(s): new PacketIsServerOnline(String bungeename);
[/SPOILER]
[SPOILER="PacketKickAllPlayers"]
Since: 1.0.0
Description: Kicks all Players on the network.
Returns: -
Constructor(s): new PacketKickAllPlayers(String message);
[/SPOILER]
[SPOILER="PacketKickPlayer"]
Since: 1.0.0
Description: Packet used to kick a player from the network.
Returns: -
Constructor(s): new PacketKickPlayer(UUID uuid, String message);
[/SPOILER]
[SPOILER="PacketMessageAllPlayers"]
Since: 1.0.0
Description: Packet used to send a message to all players on the network.
Returns: -
Constructor(s): new PacketMessageAllPlayers(String message);
[/SPOILER]
[SPOILER="PacketMessagePlayer"]
Since: 1.0.0
Description: Packet used to send a message to a player.
Returns: -
Constructor(s): new PacketMessagePlayer(UUID uuid, String message);
[/SPOILER]
[SPOILER="PacketRunCommand"]
Since: 1.5.1
Description: Packet used run command(s) from BungeeCord-Console.
Returns: -
Constructor(s): new PacketRunCommand(String... commands);
[/SPOILER]
[SPOILER="PacketSendActionbar"]
Since: 1.4.0
Description: Packet used to send a actionbar to a player.
Returns: -
Constructor(s): new PacketSendActionbar(UUID uuid, String actionbar);
[/SPOILER]
[SPOILER="PacketSendAllTitle"]
Since: 1.5.0
Description: Packet used to send a title to all players.
Returns: -
Constructor(s): new PacketSendTitle(PackedTitle title);
[/SPOILER]
[SPOILER="PacketSendTitle"]
Since: 1.4.0
Description: Packet used to send a title to a player.
Returns: -
Constructor(s): new PacketSendTitle(UUID uuid, PackedTitle title);
[/SPOILER]
[SPOILER="PacketStopProxy"]
Since: 1.0.0
Description: Packet used to stop the proxy.
Returns: -
Constructor(s): new PacketStopProxy();
                             new PacketStopProxy(String message);
[/SPOILER]
[SPOILER="PacketTellraw"]
Since: 1.6.2
Description: Packet used to send a JSON- or "Tellraw"-Message to a player. A JSON-String can be obtained easily by using ComponentSerializer#toString(BaseComponent) of Spigot's ChatAPI.
Returns: -
Constructor(s): new PacketTellraw(UUID uuid, String jsonString);
[/SPOILER]
[SPOILER="PacketWriteConsole"]
Since: 1.0.0
Description: Packet used to write a message to the console.
Returns: -
Constructor(s): new PacketWriteConsole(String message);
                             new PacketWriteConsole(String message, Level level);