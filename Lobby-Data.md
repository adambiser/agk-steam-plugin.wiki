# GetLobbyData
**Syntax:**<br>
GetLobbyData(hLobbySteamID as integer, key as string) as string
<br>**Description:**<br>
Gets the metadata associated with the specified key from the specified lobby.
<br>**Returns:**<br>
The value for the given key or an empty string if the key or lobby doesn't exist.
<br>**API Reference:**<br>
[ISteamMatchmaking->GetLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyData)

# GetLobbyDataCount
**Syntax:**<br>
GetLobbyDataCount(hLobbySteamID as integer) as integer
<br>**Description:**<br>
Gets the number of metadata keys set on the specified lobby.
<br>**Returns:**<br>
The number of keys for the lobby.
<br>**API Reference:**<br>
[ISteamMatchmaking->GetLobbyDataCount](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyDataCount)

# GetLobbyDataByIndexJSON
**Syntax:**<br>
GetLobbyDataByIndexJSON(hLobbySteamID as integer, index as integer) as string
<br>**Description:**<br>
Gets a lobby metadata key/value pair by index.
<br>**Returns:**<br>
A JSON string of the key/value pair at the given index.
```
Type KeyValuePair
	Key as string
	Value as string
EndType
```
<br>**API Reference:**<br>
[ISteamMatchmaking->GetLobbyDataByIndex](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyDataByIndex)

# GetLobbyDataJSON
**Syntax:**<br>
GetLobbyDataJSON(hLobbySteamID as integer) as string
<br>**Description:**<br>
Gets a lobby data for a given lobby.
<br>**Returns:**<br>
A JSON string of key/value pairs for all data for a lobby.

# SetLobbyData
**Syntax:**<br>
SetLobbyData(hLobbySteamID as integer, key as string, value as string)
<br>**Description:**<br>
Sets a key/value pair in the lobby metadata.

_This can only be set by the owner of the lobby._
<br>**API Reference:**<br>
[ISteamMatchmaking->SetLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyData)

# DeleteLobbyData
**Syntax:**<br>
DeleteLobbyData(hLobbySteamID as integer, key as string) as integer
<br>**Description:**<br>
Removes a metadata key from the lobby.

_This can only be set by the owner of the lobby._
<br>**Returns:**<br>
1 when the request succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->DeleteLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#DeleteLobbyData)

# RequestLobbyData
**Syntax:**<br>
RequestLobbyData(hLobbySteamID as integer) as integer
<br>**Description:**<br>
Refreshes all of the metadata for a lobby that you're not in right now.
<br>**Returns:**<br>
1 when the request for lobby data succeeds will be reported by the LobbyDataUpdate_t callback. 0 when the request fails.
<br>**API Reference:**<br>
[ISteamMatchmaking->RequestLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RequestLobbyData)

# HasLobbyDataUpdated
**Syntax:**<br>
HasLobbyDataUpdated() as integer
<br>**Description:**<br>
Indicates whether the LobbyDataUpdate_t callback has stored lobby data update notifications.
<br>**Returns:**<br>
1 when lobby data has updated; otherwise 0.

# GetLobbyDataUpdatedLobby
**Syntax:**<br>
GetLobbyDataUpdatedLobby() as integer
<br>**Description:**<br>
HasLobbyDataUpdated must be called prior to calling this function. 
<br>**Returns:**<br>
The lobby Steam ID handle that has the updated data.

# GetLobbyDataUpdatedID
**Syntax:**<br>
GetLobbyDataUpdatedID() as integer
<br>**Description:**<br>
HasLobbyDataUpdated must be called prior to calling this function. 
<br>**Returns:**<br>
Steam ID handle of the member whose data changed or the lobby itself.

# GetLobbyMemberData
**Syntax:**<br>
GetLobbyMemberData(hLobbySteamID as integer, hUserSteamID as integer, key as string) as string
<br>**Description:**<br>
Gets per-user metadata from another player in the specified lobby.
<br>**Returns:**<br>
The value for the given key or an empty string if the key, member, or lobby doesn't exist.
<br>**API Reference:**<br>
[ISteamMatchmaking->GetLobbyMemberData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyMemberData)

# SetLobbyMemberData
**Syntax:**<br>
SetLobbyMemberData(hLobbySteamID as integer, key as string, value as string)
<br>**Description:**<br>
Sets per-user metadata for the local user.
<br>**API Reference:**<br>
[ISteamMatchmaking->SetLobbyMemberData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyMemberData)