## GetLobbyData
> GetLobbyData(hLobbySteamID as integer, key as string) as string
> * _hLobbySteamID_ - The Steam ID of the lobby to get the metadata from.  
> * _key_ - The key to get the value of.  

Gets the metadata associated with the specified key from the specified lobby.

**Returns:** The value for the given key or an empty string if the key or lobby doesn't exist.

**API Reference:**: [ISteamMatchmaking->GetLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyData)

## GetLobbyDataCount
> GetLobbyDataCount(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID of the lobby to get the data count from.  

Gets the number of metadata keys set on the specified lobby.

**Returns:** The number of keys for the lobby.

**API Reference:**: [ISteamMatchmaking->GetLobbyDataCount](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyDataCount)

## GetLobbyDataByIndexJSON
> GetLobbyDataByIndexJSON(hLobbySteamID as integer, index as integer) as string
> * _hLobbySteamID_ - This MUST be the same lobby handle used in the previous call to GetLobbyDataCount!  
> * _index_ - An index between 0 and GetLobbyDataCount.  

Gets a lobby metadata key/value pair by index.

**Returns:** A JSON string of the key/value pair at the given index.
```
Type KeyValuePair
	Key as string
	Value as string
EndType
```

**API Reference:**: [ISteamMatchmaking->GetLobbyDataByIndex](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyDataByIndex)

## GetLobbyDataJSON
> GetLobbyDataJSON(hLobbySteamID as integer) as string
> * _hLobbySteamID_ - The Steam ID of the lobby to get the metadata from.  

Gets a lobby data for a given lobby.

**Returns:** A JSON string of key/value pairs for all data for a lobby.

## SetLobbyData
> SetLobbyData(hLobbySteamID as integer, key as string, value as string)
> * _hLobbySteamID_ - The Steam ID of the lobby to set the metadata for.  
> * _key_ - The key to set the data for.  
> * _value_ - The value to set.  

Sets a key/value pair in the lobby metadata.

_This can only be set by the owner of the lobby._

**API Reference:**: [ISteamMatchmaking->SetLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyData)

## DeleteLobbyData
> DeleteLobbyData(hLobbySteamID as integer, key as string) as integer
> * _hLobbySteamID_ - The Steam ID of the lobby to delete the metadata for.  
> * _key_ - The key to delete the data for.  

Removes a metadata key from the lobby.

_This can only be set by the owner of the lobby._

**Returns:** 1 when the request succeeds; otherwise 0.

**API Reference:**: [ISteamMatchmaking->DeleteLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#DeleteLobbyData)

## RequestLobbyData
> RequestLobbyData(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID of the lobby to refresh the metadata of.  

Refreshes all of the metadata for a lobby that you're not in right now.

**Returns:** 1 when the request for lobby data succeeds will be reported by the LobbyDataUpdate_t callback. 0 when the request fails.

**API Reference:**: [ISteamMatchmaking->RequestLobbyData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RequestLobbyData), [ISteamMatchmaking->LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t)

## HasLobbyDataUpdated
> HasLobbyDataUpdated() as integer

Indicates whether the LobbyDataUpdate_t callback has stored lobby data update notifications.

**Returns:** 1 when lobby data has updated; otherwise 0.

**API Reference:**: [ISteamMatchmaking->LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t)

## GetLobbyDataUpdatedLobby
> GetLobbyDataUpdatedLobby() as integer

HasLobbyDataUpdated must be called prior to calling this function.

**Returns:** The lobby Steam ID handle that has the updated data.

**API Reference:**: [ISteamMatchmaking->LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t)

## GetLobbyDataUpdatedID
> GetLobbyDataUpdatedID() as integer

HasLobbyDataUpdated must be called prior to calling this function.

**Returns:** Steam ID handle of the member whose data changed or the lobby itself.

**API Reference:**: [ISteamMatchmaking->LobbyDataUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyDataUpdate_t)

## GetLobbyMemberData
> GetLobbyMemberData(hLobbySteamID as integer, hUserSteamID as integer, key as string) as string
> * _hLobbySteamID_ - The Steam ID handle of the lobby that the other player is in.  
> * _hUserSteamID_ - The Steam ID handle of the player to get the metadata from.  
> * _key_ - The key to get the value of.  

Gets per-user metadata from another player in the specified lobby.

**Returns:** The value for the given key or an empty string if the key, member, or lobby doesn't exist.

**API Reference:**: [ISteamMatchmaking->GetLobbyMemberData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyMemberData)

## SetLobbyMemberData
> SetLobbyMemberData(hLobbySteamID as integer, key as string, value as string)
> * _hLobbySteamID_ - The Steam ID of the lobby to set our metadata in.  
> * _key_ - The key to set the data for.  
> * _value_ - The value to set.  

Sets per-user metadata for the local user.

Each user in the lobby will be receive notification of the lobby data change via HasLobbyDataUpdated, and any new users joining will receive any existing data.

**API Reference:**: [ISteamMatchmaking->SetLobbyMemberData](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyMemberData)

