

## AddFavoriteGame
> AddFavoriteGame(appID as integer, ipv4 as string, connectPort as integer, queryPort as integer, [flags as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagNone)) as integer
> * _appID_ - The App ID of the game.  
> * _ipv4_ - The IP address of the server.  
> * _connectPort_ - The port used to connect to the server.  
> * _queryPort_ - The port used to query the server, in host order.  
> * _flags_ - Sets the whether the server should be added to the favorites list or history list.  

Adds the game server to the local favorites list or updates the time played of the server if it already exists in the list.

_The plugin sets the API call's rTime32LastPlayedOnServer parameter internally to the current client system time._

**Returns:** An integer.  This appears to be an index position, but is not defined by the API.

**Reference:**  
[ISteamMatchmaking#AddFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddFavoriteGame)  
[ISteamMatchmaking#k_unFavoriteFlagNone](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagNone)  
[ISteamMatchmaking#k_unFavoriteFlagFavorite](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagFavorite)  
[ISteamMatchmaking#k_unFavoriteFlagHistory](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagHistory)

## AddRequestLobbyListDistanceFilter
> AddRequestLobbyListDistanceFilter([eLobbyDistanceFilter as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyDistanceFilter))
> * _eLobbyDistanceFilter_ - Specifies the maximum distance.  

Sets the physical distance for which we should search for lobbies, this is based on the users IP address and a IP location map on the Steam backend.

**Reference:**  
[ISteamMatchmaking#AddRequestLobbyListDistanceFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListDistanceFilter)

## AddRequestLobbyListFilterSlotsAvailable
> AddRequestLobbyListFilterSlotsAvailable(slotsAvailable as integer)
> * _slotsAvailable_ - The number of open slots that must be open.  

Filters to only return lobbies with the specified number of open slots available.

**Reference:**  
[ISteamMatchmaking#AddRequestLobbyListFilterSlotsAvailable](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListFilterSlotsAvailable)

## AddRequestLobbyListNearValueFilter
> AddRequestLobbyListNearValueFilter(keyToMatch as string, valueToBeCloseTo as integer)
> * _keyToMatch_ - The filter key name to match.  
> * _valueToBeCloseTo_ - The value that lobbies will be sorted on.  

Sorts the results closest to the specified value.

**Reference:**  
[ISteamMatchmaking#AddRequestLobbyListNearValueFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListNearValueFilter)

## AddRequestLobbyListNumericalFilter
> AddRequestLobbyListNumericalFilter(keyToMatch as string, valueToMatch as integer, [eComparisonType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyComparison))
> * _keyToMatch_ - The filter key name to match.  
> * _valueToMatch_ - The number to match.  
> * _eComparisonType_ - The type of comparison to make.  

Adds a numerical comparison filter to the next RequestLobbyList call.

**Reference:**  
[ISteamMatchmaking#AddRequestLobbyListNumericalFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListNumericalFilter)

## AddRequestLobbyListResultCountFilter
> AddRequestLobbyListResultCountFilter(maxResults as integer)
> * _maxResults_ - The maximum number of lobbies to return.  

Sets the maximum number of lobbies to return.

**Reference:**  
[ISteamMatchmaking#AddRequestLobbyListResultCountFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListResultCountFilter)

## AddRequestLobbyListStringFilter
> AddRequestLobbyListStringFilter(keyToMatch as string, valueToMatch as string, [eComparisonType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyComparison))
> * _keyToMatch_ - The filter key name to match.  
> * _valueToMatch_ - The string to match.  
> * _eComparisonType_ - The type of comparison to make.  

Adds a string comparison filter to the next RequestLobbyList call.

**Reference:**  
[ISteamMatchmaking#AddRequestLobbyListStringFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListStringFilter)

## CreateLobby
> CreateLobby([eLobbyType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyType), maxMembers as integer) as integer
> * _eLobbyType_ - The type and visibility of this lobby. This can be changed later via SetLobbyType.  
> * _maxMembers_ - The maximum number of players that can join this lobby. This can not be above 250.  

Creates a new matchmaking lobby.  The lobby is joined once it is created.

**Returns:** A [call result handle](Callbacks-and-Call-Results#call-results) on success; otherwise 0.

**Associated Methods:**  
[GetCreateLobbyHandle](ISteamMatchmaking#GetCreateLobbyHandle)

**Reference:**  
[ISteamMatchmaking#CreateLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#CreateLobby)

## GetCreateLobbyHandle
> GetCreateLobbyHandle(hCallResult as integer) as integer
> * _hCallResult_ - A CreateLobby call result handle.  

Returns the lobby handle for the CreateLobby call.

_This method should only be used when the call result returned by [CreateLobby](ISteamMatchmaking#CreateLobby) has reported a GetCallResultCode of 1._

**Returns:** A lobby SteamID handle or 0 if the call failed.

**Reference:**  
[ISteamMatchmaking#CreateLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#CreateLobby)  
[ISteamMatchmaking#LobbyCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyCreated_t)

## DeleteLobbyData
> DeleteLobbyData(hLobbySteamID as integer, key as string) as integer
> * _hLobbySteamID_ - The Steam ID of the lobby to delete the metadata for.  
> * _key_ - The key to delete the data for.  

Removes a metadata key from the lobby.

_This can only be set by the owner of the lobby._

**Returns:** 1 when the request succeeds; otherwise 0.

**Reference:**  
[ISteamMatchmaking#DeleteLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#DeleteLobbyData)

## GetFavoriteGameAppID
> GetFavoriteGameAppID(index as integer) as integer
> * _index_ - The index of the favorite game server to get the details of. This must be between 0 and GetFavoriteGameCount() - 1  

Returns the App ID of the favorite game server by index.

_Note: You must call GetFavoriteGameCount before calling this._

**Returns:** An App ID.

**Reference:**  
[ISteamMatchmaking#GetFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGame)

## GetFavoriteGameIP
> GetFavoriteGameIP(index as integer) as string
> * _index_ - The index of the favorite game server to get the details of. This must be between 0 and GetFavoriteGameCount() - 1  

Returns the IP address of the favorite game server by index.

_Note: You must call GetFavoriteGameCount before calling this._

**Returns:** An IP address.

**Reference:**  
[ISteamMatchmaking#GetFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGame)

## GetFavoriteGameConnectionPort
> GetFavoriteGameConnectionPort(index as integer) as integer
> * _index_ - The index of the favorite game server to get the details of. This must be between 0 and GetFavoriteGameCount() - 1  

Returns the port used to connect to the favorite game server by index.

_Note: You must call GetFavoriteGameCount before calling this._

**Returns:** A port number.

**Reference:**  
[ISteamMatchmaking#GetFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGame)

## GetFavoriteGameQueryPort
> GetFavoriteGameQueryPort(index as integer) as integer
> * _index_ - The index of the favorite game server to get the details of. This must be between 0 and GetFavoriteGameCount() - 1  

Returns the port used to query the favorite game server by index.

_Note: You must call GetFavoriteGameCount before calling this._

**Returns:** A port number.

**Reference:**  
[ISteamMatchmaking#GetFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGame)

## GetFavoriteGameFlags
> GetFavoriteGameFlags(index as integer) as integer
> * _index_ - The index of the favorite game server to get the details of. This must be between 0 and GetFavoriteGameCount() - 1  

Returns the list the favorite game server is on by index.

_Note: You must call GetFavoriteGameCount before calling this._

**Returns:** 0 = FavoriteFlagNone, 1 = FavoriteFlagFavorite, or 2 = FavoriteFlagHistory

**Reference:**  
[ISteamMatchmaking#GetFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGame)

## GetFavoriteGameUnixTimeLastPlayedOnServer
> GetFavoriteGameUnixTimeLastPlayedOnServer(index as integer) as integer
> * _index_ - The index of the favorite game server to get the details of. This must be between 0 and GetFavoriteGameCount() - 1  

Returns the time the server was last added to the favorites list by index.

_Note: You must call GetFavoriteGameCount before calling this._

**Returns:** Time in Unix epoch format.

**Reference:**  
[ISteamMatchmaking#GetFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGame)

## GetFavoriteGameCount
> GetFavoriteGameCount() as integer

Gets the number of favorite and recent game servers the user has stored locally.

**Returns:** An integer.

**Reference:**  
[ISteamMatchmaking#GetFavoriteGameCount](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetFavoriteGameCount)

## GetLobbyData
> GetLobbyData(hLobbySteamID as integer, key as string) as string
> * _hLobbySteamID_ - The Steam ID of the lobby to get the metadata from.  
> * _key_ - The key to get the value of.  

Gets the metadata associated with the specified key from the specified lobby.

**Returns:** The value for the given key or an empty string if the key or lobby doesn't exist.

**Reference:**  
[ISteamMatchmaking#GetLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyData)

## GetLobbyDataJSON
> GetLobbyDataJSON(hLobbySteamID as integer) as string
> * _hLobbySteamID_ - The Steam ID of the lobby to get the metadata from.  

Gets all metadata for a given lobby.

**Returns:** A JSON string of key/value pairs for all data for a lobby.
An array to type KeyValuePair.
```
Type KeyValuePair
    Key as string
    Value as string
EndType
```

**Reference:**  
[ISteamMatchmaking#GetLobbyDataCount](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyDataCount)  
[ISteamMatchmaking#GetLobbyDataByIndex](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyDataByIndex)

## GetLobbyGameServerIP
> GetLobbyGameServerIP(hLobbySteamID as integer) as string
> * _hLobbySteamID_ - The Steam ID of the lobby to get the game server information from.  

Gets the IP address of a game server set in a lobby.

**Returns:** The IP address for the lobby game server.

**Reference:**  
[ISteamMatchmaking#GetLobbyGameServer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyGameServer)

## GetLobbyGameServerPort
> GetLobbyGameServerPort(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID of the lobby to get the game server information from.  

Gets the connection port of a game server set in a lobby.

**Returns:** The connection port for the lobby game server.

**Reference:**  
[ISteamMatchmaking#GetLobbyGameServer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyGameServer)

## GetLobbyGameServerSteamID
> GetLobbyGameServerSteamID(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID of the lobby to get the game server information from.  

Gets the Steam ID handle of a game server set in a lobby.

**Returns:** The Steam ID handle for the lobby game server.

**Reference:**  
[ISteamMatchmaking#GetLobbyGameServer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyGameServer)

## GetLobbyMemberByIndex
> GetLobbyMemberByIndex(hLobbySteamID as integer, index as integer) as integer
> * _hLobbySteamID_ - This MUST be the same lobby used in the previous call to GetNumLobbyMembers!  
> * _index_ - An index between 0 and GetNumLobbyMembers.  

Gets the Steam ID handle of the lobby member at the given index.

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamMatchmaking#GetLobbyMemberByIndex](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyMemberByIndex)

## GetLobbyMemberData
> GetLobbyMemberData(hLobbySteamID as integer, hSteamIDUser as integer, key as string) as string
> * _hLobbySteamID_ - The Steam ID handle of the lobby that the other player is in.  
> * _hSteamIDUser_ - The Steam ID handle of the player to get the metadata from.  
> * _key_ - The key to get the value of.  

Gets per-user metadata from another player in the specified lobby.

**Returns:** The value for the given key or an empty string if the key, member, or lobby doesn't exist.

**Reference:**  
[ISteamMatchmaking#GetLobbyMemberData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyMemberData)

## GetLobbyMemberLimit
> GetLobbyMemberLimit(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to get the member limit of.  

The current limit on the number of users who can join the lobby.

**Returns:** A positive integer or 0 if no limit.

**Reference:**  
[ISteamMatchmaking#GetLobbyMemberLimit](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyMemberLimit)

## GetLobbyOwner
> GetLobbyOwner(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to get the owner of.  

Returns the current lobby owner.

**Returns:** A steam ID handle or 0.

**Reference:**  
[ISteamMatchmaking#GetLobbyOwner](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyOwner)

## GetNumLobbyMembers
> GetNumLobbyMembers(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to get the number of members of.  

Gets the number of users in a lobby.

**Returns:** The number of members in the lobby, 0 if the current user has no data from the lobby.

**Reference:**  
[ISteamMatchmaking#GetNumLobbyMembers](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetNumLobbyMembers)

## InviteUserToLobby
> InviteUserToLobby(hLobbySteamID as integer, hInviteeSteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to invite the user to.  
> * _hInviteeSteamID_ - The Steam ID handle of the person who will be invited.  

Invite another user to the lobby.

**Returns:** 1 when the invitation was sent successfully; otherwise 0.

**Reference:**  
[ISteamMatchmaking#InviteUserToLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#InviteUserToLobby)

## JoinLobby
> JoinLobby(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby  

Joins an existing lobby.

**Returns:** A [call result handle](Callbacks-and-Call-Results#call-results) on success; otherwise 0.

**Associated Methods:**  
[GetJoinLobbyChatRoomEnterResponse](ISteamMatchmaking#GetJoinLobbyChatRoomEnterResponse)  
[GetJoinLobbyHandle](ISteamMatchmaking#GetJoinLobbyHandle)  
[GetJoinLobbyLocked](ISteamMatchmaking#GetJoinLobbyLocked)

**Reference:**  
[ISteamMatchmaking#JoinLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#JoinLobby)

## GetJoinLobbyChatRoomEnterResponse
> GetJoinLobbyChatRoomEnterResponse(hCallResult as integer) as integer
> * _hCallResult_ - A JoinLobby call result handle.  

Returns the EChatRoomEnterResponse for the JoinLobby call.

_This method should only be used when the call result returned by [JoinLobby](ISteamMatchmaking#JoinLobby) has reported a GetCallResultCode of 1._

**Returns:** [An EChatRoomEnterResponse value.](https://partner.steamgames.com/doc/api/steam_api#EChatRoomEnterResponse)

**Reference:**  
[ISteamMatchmaking#LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)  
[ISteamMatchmaking#JoinLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#JoinLobby)

## GetJoinLobbyHandle
> GetJoinLobbyHandle(hCallResult as integer) as integer
> * _hCallResult_ - A JoinLobby call result handle.  

Returns the lobby Steam ID handle for the JoinLobby call.

_This method should only be used when the call result returned by [JoinLobby](ISteamMatchmaking#JoinLobby) has reported a GetCallResultCode of 1._

**Returns:** The lobby Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)  
[ISteamMatchmaking#JoinLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#JoinLobby)

## GetJoinLobbyLocked
> GetJoinLobbyLocked(hCallResult as integer) as integer
> * _hCallResult_ - A JoinLobby call result handle.  

Returns whether the lobby is locked for the JoinLobby call.

_This method should only be used when the call result returned by [JoinLobby](ISteamMatchmaking#JoinLobby) has reported a GetCallResultCode of 1._

**Returns:** 1 if only invited users can join the lobby; otherwise 0.

**Reference:**  
[ISteamMatchmaking#LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)  
[ISteamMatchmaking#JoinLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#JoinLobby)

## LeaveLobby
> LeaveLobby(hLobbySteamID as integer)
> * _hLobbySteamID_ - The Steam ID handle of the lobby to leave.  

Leave a lobby that the user is currently in; this will take effect immediately on the client side, other users in the lobby will be notified by a LobbyChatUpdate_t callback.

**Reference:**  
[ISteamMatchmaking#LeaveLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LeaveLobby)

## RemoveFavoriteGame
> RemoveFavoriteGame(appID as integer, ipv4 as string, connectPort as integer, queryPort as integer, [flags as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagNone)) as integer
> * _appID_ - The App ID of the game.  
> * _ipv4_ - The IP address of the server.  
> * _connectPort_ - The port used to connect to the server, in host order.  
> * _queryPort_ - The port used to query the server, in host order.  
> * _flags_ - Whether the server is on the favorites list or history list. See k_unFavoriteFlagNone for more information.  

Removes the game server from the local favorites list.

**Returns:** 1 if the server was removed; otherwise, 0 if the specified server was not on the users local favorites list.

**Reference:**  
[ISteamMatchmaking#RemoveFavoriteGame](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RemoveFavoriteGame)  
[ISteamMatchmaking#k_unFavoriteFlagNone](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagNone)  
[ISteamMatchmaking#k_unFavoriteFlagFavorite](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagFavorite)  
[ISteamMatchmaking#k_unFavoriteFlagHistory](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagHistory)

## RequestLobbyData
> RequestLobbyData(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID of the lobby to refresh the metadata of.  

Refreshes all of the metadata for a lobby that you're not in right now.

**Returns:** 1 when the request for lobby data succeeds will be reported by the LobbyDataUpdate_t callback. 0 when the request fails.

**Reference:**  
[ISteamMatchmaking#RequestLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RequestLobbyData)  
[ISteamMatchmaking#LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t)

## RequestLobbyList
> RequestLobbyList() as integer

Request a filtered list of relevant lobbies.

**Returns:** A [call result handle](Callbacks-and-Call-Results#call-results) on success; otherwise 0.

**Associated Methods:**  
[GetRequestLobbyListCount](ISteamMatchmaking#GetRequestLobbyListCount)  
[GetRequestLobbyListHandle](ISteamMatchmaking#GetRequestLobbyListHandle)

**Reference:**  
[ISteamMatchmaking#RequestLobbyList](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RequestLobbyList)

## GetRequestLobbyListCount
> GetRequestLobbyListCount(hCallResult as integer) as integer
> * _hCallResult_ - A RequestLobbyList call result handle.  

Gets the number of lobbies returned by the RequestLobbyList call.

_This method should only be used when the call result returned by [RequestLobbyList](ISteamMatchmaking#RequestLobbyList) has reported a GetCallResultCode of 1._

**Returns:** The list count.

**Reference:**  
[ISteamMatchmaking#LobbyMatchList_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyMatchList_t)  
[ISteamMatchmaking#RequestLobbyList](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RequestLobbyList)

## GetRequestLobbyListHandle
> GetRequestLobbyListHandle(hCallResult as integer, index as integer) as integer
> * _hCallResult_ - A RequestLobbyList call result handle.  
> * _index_ - The lobby index.  

Gets the lobby Steam ID handle returned by the RequestLobbyList call by index.

_This method should only be used when the call result returned by [RequestLobbyList](ISteamMatchmaking#RequestLobbyList) has reported a GetCallResultCode of 1._

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyMatchList_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyMatchList_t)  
[ISteamMatchmaking#RequestLobbyList](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RequestLobbyList)

## SendLobbyChatMessageMemblock
> SendLobbyChatMessageMemblock(hLobbySteamID as integer, memblockID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to send the chat message to.  
> * _memblockID_ - A memblock containing the message to send.  

Broadcasts a chat message to the all of the users in the lobby.

**Returns:** 1 when the send succeeds; otherwise 0.

**Reference:**  
[ISteamMatchmaking#SendLobbyChatMessage](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SendLobbyChatMessage)

## SendLobbyChatMessage
> SendLobbyChatMessage(hLobbySteamID as integer, message as string) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to send the chat message to.  
> * _message_ - The message to send.  

Broadcasts a chat message to the all of the users in the lobby.

**Returns:** 1 when the send succeeds; otherwise 0.

**Reference:**  
[ISteamMatchmaking#SendLobbyChatMessage](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SendLobbyChatMessage)

## SetLobbyData
> SetLobbyData(hLobbySteamID as integer, key as string, value as string)
> * _hLobbySteamID_ - The Steam ID of the lobby to set the metadata for.  
> * _key_ - The key to set the data for.  
> * _value_ - The value to set.  

Sets a key/value pair in the lobby metadata.

_This can only be set by the owner of the lobby._

**Reference:**  
[ISteamMatchmaking#SetLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyData)

## SetLobbyGameServer
> SetLobbyGameServer(hLobbySteamID as integer, gameServerIP as string, gameServerPort as integer, hGameServerSteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to set the game server information for.  
> * _gameServerIP_ - Sets the IP address of the game server.  
> * _gameServerPort_ - Sets the connection port of the game server.  
> * _hGameServerSteamID_ - Sets the Steam ID handle of the game server.  

Sets the game server associated with the lobby.  This method only accepts IPv4 addresses.
Either an IP/port or a Game Server SteamID handle must be given.

_This can only be set by the owner of the lobby._

**Returns:** 1 when the call succeeds; otherwise 0.

**Reference:**  
[ISteamMatchmaking#SetLobbyGameServer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyGameServer)

## SetLobbyJoinable
> SetLobbyJoinable(hLobbySteamID as integer, lobbyJoinable as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby  
> * _lobbyJoinable_ - 1 to allow or 0 to disallow users to join this lobby.  

Sets whether or not a lobby is joinable by other players. This always defaults to enabled for a new lobby.

_This can only be set by the owner of the lobby._

**Returns:** 1 when the call succeeds; otherwise 0.

**Reference:**  
[ISteamMatchmaking#SetLobbyJoinable](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyJoinable)

## SetLobbyMemberData
> SetLobbyMemberData(hLobbySteamID as integer, key as string, value as string)
> * _hLobbySteamID_ - The Steam ID of the lobby to set our metadata in.  
> * _key_ - The key to set the data for.  
> * _value_ - The value to set.  

Sets per-user metadata for the local user.

Each user in the lobby will be receive notification of the lobby data change via HasLobbyDataUpdated, and any new users joining will receive any existing data.

**Reference:**  
[ISteamMatchmaking#SetLobbyMemberData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyMemberData)

## SetLobbyMemberLimit
> SetLobbyMemberLimit(hLobbySteamID as integer, maxMembers as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to set the member limit for.  
> * _maxMembers_ - The maximum number of players allowed in this lobby. This can not be above 250.  

Set the maximum number of players that can join the lobby.

_This can only be set by the owner of the lobby._

**Returns:** 1 if the limit was successfully set; otherwise 0.

**Reference:**  
[ISteamMatchmaking#SetLobbyMemberLimit](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyMemberLimit)

## SetLobbyOwner
> SetLobbyOwner(hLobbySteamID as integer, hNewOwnerSteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby where the owner change will take place.  
> * _hNewOwnerSteamID_ - The Steam ID handle of the user that will be the new owner of the lobby, they must be in the lobby.  

Changes who the lobby owner is.
Triggers HasLobbyChatUpdate for all lobby members.

_This can only be set by the owner of the lobby._

**Returns:** 1 if the owner is successfully changed; otherwise 0.

**Reference:**  
[ISteamMatchmaking#SetLobbyOwner](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyOwner)

## SetLobbyType
> SetLobbyType(hLobbySteamID as integer, [eLobbyType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyType)) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby  
> * _eLobbyType_ - The new lobby type to that will be set.  

Updates what type of lobby this is.

_This can only be set by the owner of the lobby._

**Returns:** 1 when the call succeeds; otherwise 0.

**Reference:**  
[ISteamMatchmaking#SetLobbyType](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyType)

## HasFavoritesListChangedResponse
> HasFavoritesListChangedResponse() as integer

Triggered when a favorites list change message has been received.

**Returns:** 1 when the callback has more responses to process; otherwise 0.

**Associated Methods:**  
[GetFavoritesListChangedIP](ISteamMatchmaking#GetFavoritesListChangedIP)  
[GetFavoritesListChangedQueryPort](ISteamMatchmaking#GetFavoritesListChangedQueryPort)  
[GetFavoritesListChangedConnectionPort](ISteamMatchmaking#GetFavoritesListChangedConnectionPort)  
[GetFavoritesListChangedAppID](ISteamMatchmaking#GetFavoritesListChangedAppID)  
[GetFavoritesListChangedFlags](ISteamMatchmaking#GetFavoritesListChangedFlags)  
[GetFavoritesListChangedIsAdd](ISteamMatchmaking#GetFavoritesListChangedIsAdd)  
[GetFavoritesListChangedAccountID](ISteamMatchmaking#GetFavoritesListChangedAccountID)

**Reference:**  
[ISteamMatchmaking#FavoritesListAccountsUpdated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#FavoritesListAccountsUpdated_t)

## GetFavoritesListChangedIP
> GetFavoritesListChangedIP() as string

Gets the IP of the current FavoritesListAccountsUpdated_t callback reponse.
When an empty string, reload the entire list; otherwise it means just one server.

_This method should only be used when HasFavoritesListChangedResponse has returned 1._

**Returns:** An IP address or empty string.

**Reference:**  
[ISteamMatchmaking#FavoritesListAccountsUpdated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#FavoritesListAccountsUpdated_t)

## GetFavoritesListChangedQueryPort
> GetFavoritesListChangedQueryPort() as integer

Gets the query port of the current FavoritesListAccountsUpdated_t callback reponse.

_This method should only be used when HasFavoritesListChangedResponse has returned 1._

**Returns:** An integer.

**Reference:**  
[ISteamMatchmaking#FavoritesListAccountsUpdated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#FavoritesListAccountsUpdated_t)

## GetFavoritesListChangedConnectionPort
> GetFavoritesListChangedConnectionPort() as integer

Gets the connection port of the current FavoritesListAccountsUpdated_t callback reponse.

_This method should only be used when HasFavoritesListChangedResponse has returned 1._

**Returns:** An integer.

**Reference:**  
[ISteamMatchmaking#FavoritesListAccountsUpdated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#FavoritesListAccountsUpdated_t)

## GetFavoritesListChangedAppID
> GetFavoritesListChangedAppID() as integer

Gets the App ID of the game server for the current FavoritesListAccountsUpdated_t callback reponse.

_This method should only be used when HasFavoritesListChangedResponse has returned 1._

**Returns:** An integer.

**Reference:**  
[ISteamMatchmaking#FavoritesListAccountsUpdated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#FavoritesListAccountsUpdated_t)

## GetFavoritesListChangedFlags
> GetFavoritesListChangedFlags() as integer

Gets the query port of the current FavoritesListAccountsUpdated_t callback reponse.

_This method should only be used when HasFavoritesListChangedResponse has returned 1._

**Returns:** Whether the server is on the favorites list or history list. See k_unFavoriteFlagNone for more information.

**Reference:**  
[ISteamMatchmaking#FavoritesListAccountsUpdated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#FavoritesListAccountsUpdated_t)  
[ISteamMatchmaking#k_unFavoriteFlagNone](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagNone)  
[ISteamMatchmaking#k_unFavoriteFlagFavorite](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagFavorite)  
[ISteamMatchmaking#k_unFavoriteFlagHistory](https://partner.steamgames.com/doc/api/ISteamMatchmaking#k_unFavoriteFlagHistory)

## GetFavoritesListChangedIsAdd
> GetFavoritesListChangedIsAdd() as integer

Gets whether the game server was added (1) or removed (0) from the list for the current FavoritesListAccountsUpdated_t callback reponse.

_This method should only be used when HasFavoritesListChangedResponse has returned 1._

**Returns:** 1 if added, 0 if removed.

**Reference:**  
[ISteamMatchmaking#FavoritesListAccountsUpdated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#FavoritesListAccountsUpdated_t)

## GetFavoritesListChangedAccountID
> GetFavoritesListChangedAccountID() as integer

Gets the account ID of the current FavoritesListAccountsUpdated_t callback reponse.

_This method should only be used when HasFavoritesListChangedResponse has returned 1._

**Returns:** An integer.

**Reference:**  
[ISteamMatchmaking#FavoritesListAccountsUpdated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#FavoritesListAccountsUpdated_t)

## HasLobbyChatMessageResponse
> HasLobbyChatMessageResponse() as integer

Triggered when a lobby chat message has been received.

**Returns:** 1 when the callback has more responses to process; otherwise 0.

**Associated Methods:**  
[GetLobbyChatMessageLobby](ISteamMatchmaking#GetLobbyChatMessageLobby)  
[GetLobbyChatMessageUser](ISteamMatchmaking#GetLobbyChatMessageUser)  
[GetLobbyChatMessageText](ISteamMatchmaking#GetLobbyChatMessageText)

**Reference:**  
[ISteamMatchmaking#LobbyChatMsg_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatMsg_t)

## GetLobbyChatMessageLobby
> GetLobbyChatMessageLobby() as integer

Gets the lobby for the current LobbyChatMsg_t callback response.

_This method should only be used when HasLobbyChatMessageResponse has returned 1._

**Returns:** A lobby Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyChatMsg_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatMsg_t)

## GetLobbyChatMessageUser
> GetLobbyChatMessageUser() as integer

Gets the Steam ID handle of the user for the current LobbyChatMsg_t callback response.

_This method should only be used when HasLobbyChatMessageResponse has returned 1._

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamMatchmaking#GetLobbyChatEntry](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyChatEntry)  
[ISteamMatchmaking#LobbyChatMsg_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatMsg_t)

## GetLobbyChatMessageMemblock
> GetLobbyChatMessageMemblock() as integer

Gets the chat message in a memblock for the current LobbyChatMsg_t callback response.
The memblock will be deleted the next time HasLobbyChatMessageResponse is called.

**Returns:** A memblock containing the contents of the chat message.

**Reference:**  
[ISteamMatchmaking#GetLobbyChatEntry](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyChatEntry)  
[ISteamMatchmaking#LobbyChatMsg_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatMsg_t)

## GetLobbyChatMessageText
> GetLobbyChatMessageText() as string

Gets the chat message as text for the current LobbyChatMsg_t callback response.

_This method should only be used when HasLobbyChatMessageResponse has returned 1._

**Returns:** The contents of the chat message.

**Reference:**  
[ISteamMatchmaking#GetLobbyChatEntry](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyChatEntry)  
[ISteamMatchmaking#LobbyChatMsg_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatMsg_t)

## HasLobbyChatUpdateResponse
> HasLobbyChatUpdateResponse() as integer

Triggered when a lobby chat room state has changed, this is usually sent when a user has joined or left the lobby.

**Returns:** 1 when the callback has more responses to process; otherwise 0.

**Associated Methods:**  
[GetLobbyChatUpdateLobby](ISteamMatchmaking#GetLobbyChatUpdateLobby)  
[GetLobbyChatUpdateUserChanged](ISteamMatchmaking#GetLobbyChatUpdateUserChanged)  
[GetLobbyChatUpdateUserState](ISteamMatchmaking#GetLobbyChatUpdateUserState)  
[GetLobbyChatUpdateUserMakingChange](ISteamMatchmaking#GetLobbyChatUpdateUserMakingChange)

**Reference:**  
[ISteamMatchmaking#LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t)

## GetLobbyChatUpdateLobby
> GetLobbyChatUpdateLobby() as integer

The lobby for the current LobbyChatUpdate_t callback response.

_This method should only be used when HasLobbyChatUpdateResponse has returned 1._

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t)

## GetLobbyChatUpdateUserChanged
> GetLobbyChatUpdateUserChanged() as integer

The user whose status in the lobby has changed for the current LobbyChatUpdate_t callback response.

_This method should only be used when HasLobbyChatUpdateResponse has returned 1._

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t)

## GetLobbyChatUpdateUserState
> GetLobbyChatUpdateUserState() as integer

The new user state for the user whose status changed for the current LobbyChatUpdate_t callback response.

_This method should only be used when HasLobbyChatUpdateResponse has returned 1._

**Returns:** [EChatMemberStateChange bit data](https://partner.steamgames.com/doc/api/ISteamMatchmaking#EChatMemberStateChange)

**Reference:**  
[ISteamMatchmaking#LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t)

## GetLobbyChatUpdateUserMakingChange
> GetLobbyChatUpdateUserMakingChange() as integer

Chat member who made the change for the current LobbyChatUpdate_t callback response.

_This method should only be used when HasLobbyChatUpdateResponse has returned 1._

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t)

## HasLobbyDataUpdateResponse
> HasLobbyDataUpdateResponse() as integer

Triggered when the lobby metadata has changed.

**Returns:** 1 when the callback has more responses to process; otherwise 0.

**Associated Methods:**  
[GetLobbyDataUpdateLobby](ISteamMatchmaking#GetLobbyDataUpdateLobby)  
[GetLobbyDataUpdateMember](ISteamMatchmaking#GetLobbyDataUpdateMember)  
[GetLobbyDataUpdateSuccess](ISteamMatchmaking#GetLobbyDataUpdateSuccess)

**Reference:**  
[ISteamMatchmaking#LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t)

## GetLobbyDataUpdateLobby
> GetLobbyDataUpdateLobby() as integer

Returns the lobby whose metadata has changed for the current LobbyDataUpdate_t callback response.

_This method should only be used when HasLobbyDataUpdateResponse has returned 1._

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t)

## GetLobbyDataUpdateMember
> GetLobbyDataUpdateMember() as integer

Returns the handle of the member whose metadata has changed for the current LobbyDataUpdate_t callback response.
If this value is a user in the lobby, then use GetLobbyMemberData to access per-user details;
otherwise, if GetLobbyDataUpdateMember == GetLobbyDataUpdateLobby, use GetLobbyData to access the lobby metadata.

_This method should only be used when HasLobbyDataUpdateResponse has returned 1._

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t)

## GetLobbyDataUpdateSuccess
> GetLobbyDataUpdateSuccess() as integer

Returns the success of the lobby data update for the current LobbyDataUpdate_t callback response.

_This method should only be used when HasLobbyDataUpdateResponse has returned 1._

**Returns:** 1 if the lobby data was successfully changed, otherwise 0.

**Reference:**  
[ISteamMatchmaking#LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t)

## HasLobbyEnterResponse
> HasLobbyEnterResponse() as integer

Recieved upon attempting to enter a lobby. Lobby metadata is available to use immediately after receiving this.

**Returns:** 1 when the callback has more responses to process; otherwise 0.

**Associated Methods:**  
[GetLobbyEnterChatRoomEnterResponse](ISteamMatchmaking#GetLobbyEnterChatRoomEnterResponse)  
[GetLobbyEnterLobby](ISteamMatchmaking#GetLobbyEnterLobby)  
[GetLobbyEnterLocked](ISteamMatchmaking#GetLobbyEnterLocked)

**Reference:**  
[ISteamMatchmaking#LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)

## GetLobbyEnterChatRoomEnterResponse
> GetLobbyEnterChatRoomEnterResponse() as integer

Gets EChatRoomEnterResponse for the current LobbyEnter_t callback response.

_This method should only be used when HasLobbyEnterResponse has returned 1._

**Returns:** [An EChatRoomEnterResponse value.](https://partner.steamgames.com/doc/api/steam_api#EChatRoomEnterResponse)

**Reference:**  
[ISteamMatchmaking#LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)

## GetLobbyEnterLobby
> GetLobbyEnterLobby() as integer

Returns the lobby for the current LobbyEnter_t callback response.

_This method should only be used when HasLobbyEnterResponse has returned 1._

**Returns:** The lobby Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)

## GetLobbyEnterLocked
> GetLobbyEnterLocked() as integer

Returns the locked value for the current LobbyEnter_t callback response.

_This method should only be used when HasLobbyEnterResponse has returned 1._

**Returns:** 1 if only invited users can join the lobby; otherwise 0.

**Reference:**  
[ISteamMatchmaking#LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)

## HasLobbyGameCreatedResponse
> HasLobbyGameCreatedResponse() as integer

Indicates that a lobby game was created since the last call.
_This can only be read once per lobby game creation!_

**Returns:** 1 when a lobby game was created; otherwise 0.

**Associated Methods:**  
[GetLobbyGameCreatedGameServer](ISteamMatchmaking#GetLobbyGameCreatedGameServer)  
[GetLobbyGameCreatedLobby](ISteamMatchmaking#GetLobbyGameCreatedLobby)  
[GetLobbyGameCreatedIP](ISteamMatchmaking#GetLobbyGameCreatedIP)  
[GetLobbyGameCreatedPort](ISteamMatchmaking#GetLobbyGameCreatedPort)

**Reference:**  
[ISteamMatchmaking#LobbyGameCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyGameCreated_t)

## GetLobbyGameCreatedGameServer
> GetLobbyGameCreatedGameServer() as integer

Returns the current game server Steam ID handle for the LobbyGameCreated_t callback.

_This method should only be used when HasLobbyGameCreatedResponse has returned 1._

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyGameCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyGameCreated_t)

## GetLobbyGameCreatedLobby
> GetLobbyGameCreatedLobby() as integer

Returns the Steam ID handle of the lobby that set the game server for the current LobbyGameCreated_t callback response.

_This method should only be used when HasLobbyGameCreatedResponse has returned 1._

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyGameCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyGameCreated_t)

## GetLobbyGameCreatedIP
> GetLobbyGameCreatedIP() as string

Returns the IP address of the game server for the current LobbyGameCreated_t callback response.

_This method should only be used when HasLobbyGameCreatedResponse has returned 1._

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyGameCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyGameCreated_t)

## GetLobbyGameCreatedPort
> GetLobbyGameCreatedPort() as integer

Returns the connection port of the game server for the current LobbyGameCreated_t callback response.

_This method should only be used when HasLobbyGameCreatedResponse has returned 1._

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamMatchmaking#LobbyGameCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyGameCreated_t)

