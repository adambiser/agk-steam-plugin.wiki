# AddFavoriteGame
**Syntax:**<br>
AddFavoriteGame(appID as integer, ip as string, connectPort as integer, queryPort as integer, flags as integer) as integer
<br>**Description:**<br>
Adds the game server to the local favorites list or updates the time played of the server if it already exists in the list.

_The plugin sets the API call's rTime32LastPlayedOnServer parameter internally to the current client system time._
<br>**Returns:**<br>
An integer.  This appears to be an index position, but is not defined by the API.
<br>**API Reference:**<br>
[ISteamMatchmaking->AddFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddFavoriteGame)

# GetFavoriteGameCount
**Syntax:**<br>
GetFavoriteGameCount() as integer
<br>**Description:**<br>
Gets the number of favorite and recent game servers the user has stored locally.
<br>**Returns:**<br>
An integer.
<br>**API Reference:**<br>
[ISteamMatchmaking->GetFavoriteGameCount](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGameCount)

# GetFavoriteGameJSON
**Syntax:**<br>
GetFavoriteGameJSON(index as integer) as string
<br>**Description:**<br>
Gets the details of the favorite game server by index.
<br>**Returns:**<br>
Returns a JSON string of the game server information that parses to the following type.
```
Type FavoriteGameInfo_t
	AppID as integer
	IPv4 as string
	ConnectPort as integer
	QueryPort as integer
	Flags as integer
	TimeLastPlayedOnServer as integer
EndType
```
<br>**API Reference:**<br>
[ISteamMatchmaking->GetFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGame)

# RemoveFavoriteGame
**Syntax:**<br>
RemoveFavoriteGame(appID as integer, ip as string, connectPort as integer, queryPort as integer, flags as integer) as integer
<br>**Description:**<br>
Removes the game server from the local favorites list.
<br>**Returns:**<br>
1 when the calls succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->RemoveFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RemoveFavoriteGame)