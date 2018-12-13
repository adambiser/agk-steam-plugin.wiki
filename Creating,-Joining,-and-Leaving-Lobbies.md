## CreateLobby
> CreateLobby([eLobbyType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyType), maxMembers as integer) as integer
> * _eLobbyType_ - The type and visibility of this lobby. This can be changed later via SetLobbyType.  
> * _maxMembers_ - The maximum number of players that can join this lobby. This can not be above 250.  

_[This command is initiates a call result.](Callbacks-and-Call-Results#call-results)_

Create a new matchmaking lobby.

**Returns:** 1 when the request succeeds; otherwise 0.

**API Reference:**: [ISteamMatchmaking->CreateLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#CreateLobby), [ISteamMatchmaking->ELobbyType](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyType)

## GetLobbyCreateCallbackState
> GetLobbyCreateCallbackState() as integer

_Since the user will enter the lobby they create, GetLobbyEnterCallbackState can be checked and this callback isn't really necessary._

Returns The state of the CreateLobby callback.

**Returns:** [A callback state.](Callbacks-and-Call-Results#states)

## GetLobbyCreatedID
> GetLobbyCreatedID() as integer

Gets the handle of the lobby created by CreateLobby.

**Returns:** A lobby handle or 0 if lobby creation failed.

## GetLobbyCreatedResult
> GetLobbyCreatedResult() as integer

Gets the result of the CreateLobby operation.

**Returns:** A result code as outlined at [LobbyCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyCreated_t).

**API Reference:**: [ISteamMatchmaking->LobbyCreated_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyCreated_t)

## SetLobbyJoinable
> SetLobbyJoinable(hLobbySteamID as integer, lobbyJoinable as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby  
> * _lobbyJoinable_ - 1 to allow or 0 to disallow users to join this lobby.  

Sets whether or not a lobby is joinable by other players. This always defaults to enabled for a new lobby.

_This can only be set by the owner of the lobby._

**Returns:** 1 when the call succeeds; otherwise 0.

**API Reference:**: [ISteamMatchmaking->SetLobbyJoinable](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyJoinable)

## SetLobbyType
> SetLobbyType(hLobbySteamID as integer, [eLobbyType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyType)) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby  
> * _eLobbyType_ - The new lobby type to that will be set.  

Updates what type of lobby this is.

_This can only be set by the owner of the lobby._

**Returns:** 1 when the call succeeds; otherwise 0.

**API Reference:**: [ISteamMatchmaking->SetLobbyType](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SetLobbyType), [ISteamMatchmaking->ELobbyType](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyType)

## JoinLobby
> JoinLobby(hLobbySteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby  

_[This command is initiates a call result.](Callbacks-and-Call-Results#call-results)_

Joins an existing lobby.

**Returns:** 1 when the request succeeds; otherwise 0.

**API Reference:**: [ISteamMatchmaking->JoinLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#JoinLobby)

## GetLobbyEnterCallbackState
> GetLobbyEnterCallbackState() as integer

Returns the state of the LobbyEnter_t call result initialized by CreateLobby or JoinLobby.

**Returns:** [A callback state.](Callbacks-and-Call-Results#states)

**API Reference:**: [ISteamMatchmaking->LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)

## GetLobbyEnterID
> GetLobbyEnterID() as integer

Gets the handle of the lobby Steam ID entered returned by the LobbyEnter_t call result.

**Returns:** A lobby Steam ID handle or 0 if the LobbyEnter_t call result failed.

**API Reference:**: [ISteamMatchmaking->LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)

## GetLobbyEnterBlocked
> GetLobbyEnterBlocked() as integer

Gets whether only invited users may enter a lobby as returned by the LobbyEnter_t call result.

**Returns:** 1 if only invited users may enter; otherwise 0.

**API Reference:**: [ISteamMatchmaking->LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)

## GetLobbyEnterResponse
> GetLobbyEnterResponse() as integer

Gets the response returned by the LobbyEnter_t call result.

**Returns:** A result code as outlined at [LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t).

**API Reference:**: [ISteamMatchmaking->LobbyEnter_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyEnter_t)

## InviteUserToLobby
> InviteUserToLobby(hLobbySteamID as integer, hInviteeSteamID as integer) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to invite the user to.  
> * _hInviteeSteamID_ - The Steam ID handle of the person who will be invited.  

Invite another user to the lobby.

**Returns:** 1 when the invitation was sent successfully; otherwise 0.

**API Reference:**: [ISteamMatchmaking->InviteUserToLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#InviteUserToLobby)

## HasGameLobbyJoinRequest
> HasGameLobbyJoinRequest() as integer

Gets whether the user has accepted a request to join a game lobby.

**Returns:** 1 when the user has accepted a request to join a game lobby; otherwise 0.

**API Reference:**: [ISteamFriends->GameLobbyJoinRequested_t](https://partner.steamgames.com/doc/api/ISteamFriends#GameLobbyJoinRequested_t)

## GetGameLobbyJoinRequestedLobby
> GetGameLobbyJoinRequestedLobby() as integer

Gets the lobby Steam ID handle to which the user was invited.

**Returns:** A lobby Steam ID handle or 0.

## LeaveLobby
> LeaveLobby(hLobbySteamID as integer)
> * _hLobbySteamID_ - The Steam ID handle of the lobby to leave.  

Leave a lobby that the user is currently in; this will take effect immediately on the client side, other users in the lobby will be notified by a LobbyChatUpdate_t callback.

**API Reference:**: [ISteamMatchmaking->LeaveLobby](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LeaveLobby)

