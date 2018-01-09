# CreateLobby
**Syntax:**<br>
CreateLobby([eLobbyType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyType), maxMembers as integer) as integer
<br>**Description:**<br>
_[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)_

Create a new matchmaking lobby.
<br>**Returns:**<br>
1 when the request succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->CreateLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#CreateLobby)

# GetLobbyCreateCallbackState
**Syntax:**<br>
GetLobbyCreateCallbackState() as integer
<br>**Description:**<br>
_Since the user will enter the lobby they create, GetLobbyEnterCallbackState can be checked and this callback isn't really necessary._

Returns the state of the CreateLobby callback.
<br>**Returns:**<br>
[A callback state.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#states)

# GetLobbyCreatedID
**Syntax:**<br>
GetLobbyCreatedID() as integer
<br>**Description:**<br>
Gets the handle of the lobby created by CreateLobby.
<br>**Returns:**<br>
A lobby handle or 0 if lobby creation failed.

# GetLobbyCreatedResult
**Syntax:**<br>
GetLobbyCreatedResult() as integer
<br>**Description:**<br>
Gets the result of the CreateLobby operation.
<br>**Returns:**<br>
A result code as outlined at [LobbyCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyCreated_t).

# SetLobbyJoinable
**Syntax:**<br>
SetLobbyJoinable(hLobbySteamID as integer, lobbyJoinable as integer) as integer
<br>**Description:**<br>
Sets whether or not a lobby is joinable by other players. This always defaults to enabled for a new lobby.

_This can only be set by the owner of the lobby._
<br>**Returns:**<br>
1 when the call succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->SetLobbyJoinable](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyJoinable)

# SetLobbyType
**Syntax:**<br>
SetLobbyType(hLobbySteamID as integer, [eLobbyType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyType)) as integer
<br>**Description:**<br>
Updates what type of lobby this is.

_This can only be set by the owner of the lobby._
<br>**Returns:**<br>
1 when the call succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->SetLobbyType](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyType)

# JoinLobby
**Syntax:**<br>
JoinLobby(hLobbySteamID as integer) as integer
<br>**Description:**<br>
_[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)_

Joins an existing lobby.
<br>**Returns:**<br>
1 when the request succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->JoinLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#JoinLobby)

# GetLobbyEnterCallbackState
**Syntax:**<br>
GetLobbyEnterCallbackState() as integer
<br>**Description:**<br>
Returns the state of the LobbyEnter_t call result initialized by CreateLobby or JoinLobby.
<br>**Returns:**<br>
[A callback state.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#states)

# GetLobbyEnterID
**Syntax:**<br>
GetLobbyEnterID() as integer
<br>**Description:**<br>
Gets the handle of the lobby Steam ID entered returned by the LobbyEnter_t call result.
<br>**Returns:**<br>
A handle to a lobby Steam ID or 0 if the LobbyEnter_t call result failed.

# GetLobbyEnterBlocked
**Syntax:**<br>
GetLobbyEnterBlocked() as integer
<br>**Description:**<br>
Gets whether only invited users may enter a lobby as returned by the LobbyEnter_t call result.
<br>**Returns:**<br>
1 if only invited users may enter; otherwise 0.

# GetLobbyEnterResponse
**Syntax:**<br>
GetLobbyEnterResponse() as integer
<br>**Description:**<br>
Gets the response returned by the LobbyEnter_t call result.
<br>**Returns:**<br>
A result code as outlined at [LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t).

# InviteUserToLobby
**Syntax:**<br>
InviteUserToLobby(hLobbySteamID as integer, int hInviteeSteamID as integer) as integer
<br>**Description:**<br>
Invite another user to the lobby.
<br>**Returns:**<br>
1 when the invitation was sent successfully; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->InviteUserToLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#InviteUserToLobby)

# HasGameLobbyJoinRequest
**Syntax:**<br>
HasGameLobbyJoinRequest() as integer
<br>**Description:**<br>
Gets whether the user has accepted a request to join a game lobby.
<br>**Returns:**<br>
1 when the user has accepted a request to join a game lobby; otherwise 0.

# GetGameLobbyJoinRequestedLobby
**Syntax:**<br>
GetGameLobbyJoinRequestedLobby() as integer
<br>**Description:**<br>
Gets the lobby Steam ID handle to which the user was invited.
<br>**Returns:**<br>
A lobby Steam ID handle or 0.

# LeaveLobby
**Syntax:**<br>
LeaveLobby(hLobbySteamID) as integer
<br>**Description:**<br>
Leave a lobby that the user is currently in; this will take effect immediately on the client side, other users in the lobby will be notified by a LobbyChatUpdate_t callback.
<br>**API Reference:**<br>
[ISteamMatchmaking->LeaveLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LeaveLobby)