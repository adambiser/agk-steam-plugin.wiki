# GetLobbyOwner
**Syntax:**<br>
GetLobbyOwner(hLobbySteamID as integer) as integer
<br>**Description:**<br>
Returns the current lobby owner.
<br>**Returns:**<br>
A steam ID handle or 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->GetLobbyOwner](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyOwner)

# SetLobbyOwner
**Syntax:**<br>
SetLobbyOwner(hLobbySteamID as integer, hNewOwnerSteamID as integer) as integer
<br>**Description:**<br>
Changes who the lobby owner is.
Triggers HasLobbyChatUpdate for all lobby members.

_This can only be set by the owner of the lobby._
<br>**Returns:**<br>
1 if the owner is successfully changed; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->SetLobbyOwner](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyOwner)

# GetLobbyMemberLimit
**Syntax:**<br>
GetLobbyMemberLimit(hLobbySteamID as integer) as integer
<br>**Description:**<br>
The current limit on the number of users who can join the lobby.
<br>**Returns:**<br>
A positive integer or 0 if no limit.
<br>**API Reference:**<br>
[ISteamMatchmaking->GetLobbyMemberLimit](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyMemberLimit)

# SetLobbyMemberLimit
**Syntax:**<br>
SetLobbyMemberLimit(hLobbySteamID as integer, maxMembers as integer) as integer
<br>**Description:**<br>
Set the maximum number of players that can join the lobby. The maximum cannot be more than 250.

_This can only be set by the owner of the lobby._
<br>**Returns:**<br>
1 if the limit was successfully set; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->SetLobbyMemberLimit](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyMemberLimit)

# GetNumLobbyMembers
**Syntax:**<br>
GetNumLobbyMembers(hLobbySteamID as integer) as integer
<br>**Description:**<br>
Gets the number of users in a lobby.
<br>**Returns:**<br>
An integer.
<br>**API Reference:**<br>
[ISteamMatchmaking->GetNumLobbyMembers](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetNumLobbyMembers)

# GetLobbyMemberByIndex
**Syntax:**<br>
GetLobbyMemberByIndex(hLobbySteamID as integer, index as integer) as integer
<br>**Description:**<br>
Gets the Steam ID handle of the lobby member at the given index.
<br>**Returns:**<br>
A Steam ID handle.
<br>**API Reference:**<br>
[ISteamMatchmaking->GetLobbyMemberByIndex](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyMemberByIndex)

# HasLobbyChatUpdate
**Syntax:**<br>
HasLobbyChatUpdate() as integer
<br>**Description:**<br>
Indicates whether the LobbyChatUpdate_t callback has stored data.
A lobby chat room state has changed, this is usually sent when a user has joined or left the lobby.
<br>**Returns:**<br>
1 when there is data stored; otherwise 0.

# GetLobbyChatUpdateUserChanged
**Syntax:**<br>
GetLobbyChatUpdateUserChanged() as integer
<br>**Description:**<br>
The user whose status in the lobby has changed.
Reported by LobbyChatUpdate_t.
<br>**Returns:**<br>
A Steam ID handle.

# GetLobbyChatUpdateUserState
**Syntax:**<br>
GetLobbyChatUpdateUserState() as integer
<br>**Description:**<br>
The new user state for the user whose status changed.
Reported by LobbyChatUpdate_t.
<br>**Returns:**<br>
[EChatMemberStateChange bit data](https://partner.steamgames.com/doc/api/ISteamMatchmaking#EChatMemberStateChange)

# GetLobbyChatUpdateUserMakingChange
**Syntax:**<br>
GetLobbyChatUpdateUserMakingChange() as integer
<br>**Description:**<br>
Chat member who made the change.
Reported by LobbyChatUpdate_t.
<br>**Returns:**<br>
A Steam ID handle.