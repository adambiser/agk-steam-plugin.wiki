## GetLobbyOwner
> GetLobbyOwner(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to get the owner of.  

Returns the current lobby owner.

**Returns:** A steam ID handle or 0.

**API Reference:**: [ISteamMatchmaking->GetLobbyOwner](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyOwner)

## SetLobbyOwner
> SetLobbyOwner(hLobbySteamID as integer, hNewOwnerSteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby where the owner change will take place.  
> * _hNewOwnerSteamID_ - The Steam ID handle of the user that will be the new owner of the lobby, they must be in the lobby.  

Changes who the lobby owner is.
Triggers HasLobbyChatUpdate for all lobby members.

_This can only be set by the owner of the lobby._

**Returns:** 1 if the owner is successfully changed; otherwise 0.

**API Reference:**: [ISteamMatchmaking->SetLobbyOwner](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyOwner)

## GetLobbyMemberLimit
> GetLobbyMemberLimit(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to get the member limit of.  

The current limit on the number of users who can join the lobby.

**Returns:** A positive integer or 0 if no limit.

**API Reference:**: [ISteamMatchmaking->GetLobbyMemberLimit](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyMemberLimit)

## SetLobbyMemberLimit
> SetLobbyMemberLimit(hLobbySteamID as integer, maxMembers as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to set the member limit for.  
> * _maxMembers_ - The maximum number of players allowed in this lobby. This can not be above 250.  

Set the maximum number of players that can join the lobby.

_This can only be set by the owner of the lobby._

**Returns:** 1 if the limit was successfully set; otherwise 0.

**API Reference:**: [ISteamMatchmaking->SetLobbyMemberLimit](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyMemberLimit)

## GetNumLobbyMembers
> GetNumLobbyMembers(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to get the number of members of.  

Gets the number of users in a lobby.

**Returns:** The number of members in the lobby, 0 if the current user has no data from the lobby.

**API Reference:**: [ISteamMatchmaking->GetNumLobbyMembers](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetNumLobbyMembers)

## GetLobbyMemberByIndex
> GetLobbyMemberByIndex(hLobbySteamID as integer, index as integer) as integer
> * _hLobbySteamID_ - This MUST be the same lobby used in the previous call to GetNumLobbyMembers!  
> * _index_ - An index between 0 and GetNumLobbyMembers.  

Gets the Steam ID handle of the lobby member at the given index.

**Returns:** A Steam ID handle.

**API Reference:**: [ISteamMatchmaking->GetLobbyMemberByIndex](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyMemberByIndex)

## HasLobbyChatUpdate
> HasLobbyChatUpdate() as integer

Indicates whether the LobbyChatUpdate_t callback has stored data.
A lobby chat room state has changed, this is usually sent when a user has joined or left the lobby.

**Returns:** 1 when there is data stored; otherwise 0.

**API Reference:**: [ISteamMatchmaking->LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t)

## GetLobbyChatUpdateUserChanged
> GetLobbyChatUpdateUserChanged() as integer

The user whose status in the lobby has changed.

**Returns:** A Steam ID handle.

**API Reference:**: [ISteamMatchmaking->LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t)

## GetLobbyChatUpdateUserState
> GetLobbyChatUpdateUserState() as integer

The new user state for the user whose status changed.

**Returns:** [EChatMemberStateChange bit data](https://partner.steamgames.com/doc/api/ISteamMatchmaking#EChatMemberStateChange)

**API Reference:**: [ISteamMatchmaking->LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t)

## GetLobbyChatUpdateUserMakingChange
> GetLobbyChatUpdateUserMakingChange() as integer

Chat member who made the change.

**Returns:** A Steam ID handle.

**API Reference:**: [ISteamMatchmaking->LobbyChatUpdate_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatUpdate_t)

