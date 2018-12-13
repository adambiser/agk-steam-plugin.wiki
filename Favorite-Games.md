## AddFavoriteGame
> AddFavoriteGame(appID as integer, ip as string, connectPort as integer, queryPort as integer, [flags as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagNone)) as integer
> * _appID_ - The App ID of the game.  
> * _ip_ - The IP address of the server.  
> * _connectPort_ - The port used to connect to the server.  
> * _queryPort_ - The port used to query the server, in host order.  
> * _flags_ - Sets the whether the server should be added to the favorites list or history list.  

Adds the game server to the local favorites list or updates the time played of the server if it already exists in the list.

_The plugin sets the API call's rTime32LastPlayedOnServer parameter internally to the current client system time._

**Returns:** An integer.  This appears to be an index position, but is not defined by the API.

**API Reference:**: [ISteamMatchmaking->AddFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddFavoriteGame), [ISteamMatchmaking->k_unFavoriteFlagNone](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagNone), [ISteamMatchmaking->k_unFavoriteFlagFavorite](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagFavorite), [ISteamMatchmaking->k_unFavoriteFlagHistory](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagHistory)

## GetFavoriteGameCount
> GetFavoriteGameCount() as integer

Gets the number of favorite and recent game servers the user has stored locally.

**Returns:** An integer.

**API Reference:**: [ISteamMatchmaking->GetFavoriteGameCount](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGameCount)

## GetFavoriteGameJSON
> GetFavoriteGameJSON(index as integer) as string
> * _index_ - The index of the favorite game server to get the details of. This must be between 0 and GetFavoriteGameCount  

Gets the details of the favorite game server by index.

**Returns:** Returns a JSON string of the game server information that parses to the following type.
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

**API Reference:**: [ISteamMatchmaking->GetFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGame)

## RemoveFavoriteGame
> RemoveFavoriteGame(appID as integer, ip as string, connectPort as integer, queryPort as integer, [flags as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagNone)) as integer
> * _appID_ - The App ID of the game.  
> * _ip_ - The IP address of the server.  
> * _connectPort_ - The port used to connect to the server, in host order.  
> * _queryPort_ - The port used to query the server, in host order.  
> * _flags_ - Whether the server is on the favorites list or history list. See k_unFavoriteFlagNone for more information.  

Removes the game server from the local favorites list.

**Returns:** 1 if the server was removed; otherwise, 0 if the specified server was not on the users local favorites list.

**API Reference:**: [ISteamMatchmaking->RemoveFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RemoveFavoriteGame), [ISteamMatchmaking->k_unFavoriteFlagNone](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagNone), [ISteamMatchmaking->k_unFavoriteFlagFavorite](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagFavorite), [ISteamMatchmaking->k_unFavoriteFlagHistory](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagHistory)

