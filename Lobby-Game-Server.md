## GetLobbyGameServerJSON
> GetLobbyGameServerJSON(hLobbySteamID as integer) as string
> * _hLobbySteamID_ - The Steam ID of the lobby to get the game server information from.  

Gets the details of a game server set in a lobby.

**Returns:** A JSON string that parses to the following type.
```
Type GameServerInfo_t // aka LobbyGameCreated_t
	hLobby as integer
	IP as string
	Port as integer
	hGameServer as integer
EndType
```

**API Reference:**: [ISteamMatchmaking->GetLobbyGameServer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyGameServer)

## SetLobbyGameServer
> SetLobbyGameServer(hLobbySteamID as integer, gameServerIP as string, gameServerPort as integer, hGameServerSteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to set the game server information for.  
> * _gameServerIP_ - Sets the IP address of the game server.  
> * _gameServerPort_ - Sets the connection port of the game server.  
> * _hGameServerSteamID_ - Sets the Steam ID handle of the game server.  

Sets the game server associated with the lobby.  This function only accepts IPv4 addresses.
Either an IP/port or a Game Server SteamID handle must be given.

_This can only be set by the owner of the lobby._

**Returns:** 1 when the call succeeds; otherwise 0.

**API Reference:**: [ISteamMatchmaking->SetLobbyGameServer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyGameServer)

## HasLobbyGameCreated
> HasLobbyGameCreated() as integer

Indicates that a lobby game was created since the last call.

**Returns:** 1 when a lobby game was created; otherwise 0.

**API Reference:**: [ISteamMatchmaking->LobbyGameCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyGameCreated_t)

## GetLobbyGameCreatedJSON
> GetLobbyGameCreatedJSON() as string

Returns a JSON description of the newly-created lobby game.
_This can only be read once per lobby game creation!_

**Returns:** A JSON string that parses to the following type.
```
Type GameServerInfo_t // aka LobbyGameCreated_t
	hLobby as integer
	IP as string
	Port as integer
	hGameServer as integer
EndType
```

**API Reference:**: [ISteamMatchmaking->GetLobbyGameCreated](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyGameCreated)

