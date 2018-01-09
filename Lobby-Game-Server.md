# GetLobbyGameServerJSON
**Syntax:**<br>
GetLobbyGameServerJSON(hLobbySteamID  as integer) as string
<br>**Description:**<br>
Gets the details of a game server set in a lobby.
<br>**Returns:**<br>
A JSON string that parses to the following type.
```
Type GameServerInfo_t // aka LobbyGameCreated_t
	hLobby as integer
	IP as string
	Port as integer
	hGameServer as integer
EndType
```
<br>**API Reference:**<br>
[ISteamMatchmaking->GetLobbyGameServer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyGameServer)

# SetLobbyGameServer
**Syntax:**<br>
SetLobbyGameServer(hLobbySteamID as integer, gameServerIP as string, gameServerPort as integer, hGameServerSteamID as integer) as integer
<br>**Description:**<br>
Sets the game server associated with the lobby.  This function only accepts IPv4 addresses.
Either an IP/port or a Game Server SteamID handle must be given.

_This can only be set by the owner of the lobby._
<br>**Returns:**<br>
1 when the call succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->SetLobbyGameServer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyGameServer)

# HasLobbyGameCreated
**Syntax:**<br>
HasLobbyGameCreated() as integer
<br>**Description:**<br>
Indicates that a lobby game was created since the last call.
<br>**Returns:**<br>
1 when a lobby game was created; otherwise 0.

# GetLobbyGameCreatedJSON
**Syntax:**<br>
GetLobbyGameCreatedJSON() as string
<br>**Description:**<br>
Returns a JSON description of the newly-created lobby game.
_This can only be read once per lobby game creation!_
<br>**Returns:**<br>
A JSON string that parses to the following type.
```
Type GameServerInfo_t // aka LobbyGameCreated_t
	hLobby as integer
	IP as string
	Port as integer
	hGameServer as integer
EndType
```
<br>**API Reference:**<br>
[ISteamMatchmaking->GetLobbyGameCreated](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyGameCreated)

