## GetAccountID
> GetAccountID(hUserSteamID as integer) as integer
> * _hUserSteamID_ - A user Steam ID handle.  

Gets the the account ID (profile number) for the given Steam ID handle.

**Returns:** The account ID.

## GetSteamID3
> GetSteamID3(hUserSteamID as integer) as string
> * _hUserSteamID_ - A user Steam ID handle.  

Gets the the SteamID3 for the given Steam ID handle.

**Returns:** A string containing the SteamID3.

## GetSteamID64
> GetSteamID64(hUserSteamID as integer) as string
> * _hUserSteamID_ - A user Steam ID handle.  

Gets the the SteamID64 (profile number) for the given Steam ID handle.

**Returns:** A string containing the 64-bit SteamID64 in base 10.

## HasPersonaStateChanged
> HasPersonaStateChanged() as integer

Indicates whether the PersonaStateChange_t [[callback|Callbacks-and-Call-Results#callbacks]] has stored data.

**Returns:** 1 when there is data stored; otherwise 0.

**API Reference:**: [ISteamFriends->PersonaStateChange_t](https://partner.steamgames.com/doc/api/ISteamFriends#PersonaStateChange_t)

## GetPersonaStateChangedUser
> GetPersonaStateChangedUser() as integer

Returns a handle for m_ulSteamID stored from the PersonaStateChange_t callback.
HasPersonaStateChanged must be called prior to calling this function.

**Returns:** The SteamID handle of the user whose persona state changed

**API Reference:**: [ISteamFriends->PersonaStateChange_t](https://partner.steamgames.com/doc/api/ISteamFriends#PersonaStateChange_t)

## GetPersonaStateChangedFlags
> GetPersonaStateChangedFlags() as integer

Returns m_nChangeFlags stored from the PersonaStateChange_t callback.
HasPersonaStateChanged must be called prior to calling this function.

**Returns:** [EPersonaChange](https://partner.steamgames.com/doc/api/ISteamFriends#EPersonaChange) flag values.

**API Reference:**: [ISteamFriends->EPersonaChange](https://partner.steamgames.com/doc/api/ISteamFriends#EPersonaChange), [ISteamFriends->PersonaStateChange_t](https://partner.steamgames.com/doc/api/ISteamFriends#PersonaStateChange_t)

## RequestUserInformation
> RequestUserInformation(hUserSteamID as integer, requireNameOnly as integer) as integer
> * _hUserSteamID_ - A user Steam ID handle.  
> * _requireNameOnly_ - When 0 the avatar for the user is also loaded; otherwise only the name is loaded.  

Requests the persona name and optionally the avatar of a specified user (when requireNameOnly is 0).

**Returns:** 1 when the user data needs to be loaded and will be reported by the PersonaStateChange_t callback.  0 when the user data is already loaded.

**API Reference:**: [ISteamFriends->RequestUserInformation](https://partner.steamgames.com/doc/api/ISteamFriends#RequestUserInformation)

## GetFriendGamePlayedJSON
> GetFriendGamePlayedJSON(hUserSteamID as integer) as string
> * _hUserSteamID_ - A user Steam ID handle.  

Checks if the specified friend is in a game, and gets info about the game if they are.

**Returns:** A string representation of the FriendGameInfo_t data as a type JSON.
```
Type FriendGameInfo_t
	InGame as integer // boolean
	GameAppID as integer
	GameIP as integer
	GamePort as integer
	QueryPort as integer
	SteamIDLobby as integer // CSteamID handle
EndType
```

**API Reference:**: [ISteamFriends->GetFriendGamePlayed](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendGamePlayed)

## GetFriendPersonaName
> GetFriendPersonaName(hUserSteamID as integer) as string
> * _hUserSteamID_ - A user Steam ID handle.  

Gets the specified user's persona (display) name.

**Returns:** the user's name.

**API Reference:**: [ISteamFriends->GetFriendPersonaName](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendPersonaName)

## GetFriendPersonaState
> GetFriendPersonaState(hUserSteamID as integer) as integer
> * _hUserSteamID_ - A user Steam ID handle.  

Gets the current status of the specified user.

**Returns:** An [EPersonaState](https://partner.steamgames.com/doc/api/ISteamFriends#EPersonaState) value.

**API Reference:**: [ISteamFriends->EPersonaState](https://partner.steamgames.com/doc/api/ISteamFriends#EPersonaState), [ISteamFriends->GetFriendPersonaState](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendPersonaState)

## GetFriendRelationship
> GetFriendRelationship(hUserSteamID as integer) as integer
> * _hUserSteamID_ - A user Steam ID handle.  

Gets a relationship to a specified user.

**Returns:** An [EFriendRelationship](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendRelationship) value.

**API Reference:**: [ISteamFriends->GetFriendRelationship](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendRelationship)

## GetFriendSteamLevel
> GetFriendSteamLevel(hUserSteamID as integer) as integer
> * _hUserSteamID_ - A user Steam ID handle.  

Gets the Steam level of the specified user.

_This will return 0 unless the level has been cached by the API.  Despite how it appears that it should behave, the Steam API does not seem to fire the PersonaStateChange_t callback when Steam levels cache._

**Returns:** the user's Steam level or 0 if not loaded.

**API Reference:**: [ISteamFriends->GetFriendSteamLevel](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendSteamLevel)

## GetPlayerNickname
> GetPlayerNickname(hUserSteamID as integer) as string
> * _hUserSteamID_ - A user Steam ID handle.  

Gets the nickname that the current user has set for the specified user.

**Returns:** The player's nickname.

**API Reference:**: [ISteamFriends->GetPlayerNickname](https://partner.steamgames.com/doc/api/ISteamFriends#GetPlayerNickname)

## HasFriend
> HasFriend(hUserSteamID as integer, [friendFlags as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)) as integer
> * _hUserSteamID_ - A user Steam ID handle.  
> * _friendFlags_ - A combined union (binary "or") of one or more EFriendFlags.  

Checks if the user meets the specified criteria.

**Returns:** 1 when true, 0 when false.

**API Reference:**: [ISteamFriends->HasFriend](https://partner.steamgames.com/doc/api/ISteamFriends#HasFriend), [ISteamFriends->EFriendFlags](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)

