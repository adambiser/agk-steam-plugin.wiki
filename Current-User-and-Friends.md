# GetPersonaName
Gets the current users persona (display) name.
### Returns
string: the name
### API Reference
* [ISteamFriends->GetPersonaName](https://partner.steamgames.com/doc/api/ISteamFriends#GetPersonaName)

# GetSteamID
Gets the Steam ID of the account currently logged into the Steam client.
### Returns
integer: a SteamID handle
### API Reference
* [ISteamUser->GetSteamID](https://partner.steamgames.com/doc/api/ISteamUser#GetSteamID)

# GetSteamID64
Gets the current user's SteamID64 (profile number).
### Parameters
* integer: __hUserSteamID__ - a user SteamID handle
### Returns
string: string representation of the 64-bit SteamID64 in base 10.

# HasPersonaStateChanged
An [[indirect callback|https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks#indirect-callbacks]] indicating whether the PersonaStateChange_t callback has stored data.
### Returns
integer: 1 when there is data stored; otherwise 0.
### API Reference
* [ISteamFriends->PersonaStateChange_t](https://partner.steamgames.com/doc/api/ISteamFriends#PersonaStateChange_t)

# GetPersonaStateChangedUser
Returns a handle for m_ulSteamID stored from the PersonaStateChange_t callback.
HasPersonaStateChanged must be called prior to calling this function.
### Returns
integer: The SteamID handle of the user whose persona state changed
### API Reference
* [ISteamFriends->PersonaStateChange_t](https://partner.steamgames.com/doc/api/ISteamFriends#PersonaStateChange_t)

# GetPersonaStateChangedFlags
Returns m_nChangeFlags stored from the PersonaStateChange_t callback.
HasPersonaStateChanged must be called prior to calling this function.
### Returns
integer: [EPersonaChange](https://partner.steamgames.com/doc/api/ISteamFriends#EPersonaChange) flag values.
### API Reference
* [ISteamFriends->PersonaStateChange_t](https://partner.steamgames.com/doc/api/ISteamFriends#PersonaStateChange_t)

# RequestUserInformation
Requests the persona name and optionally the avatar of a specified user.
### Parameters
* integer: _hUserSteamID_ - a user's SteamID handle
* integer: _requireNameOnly_ - When 1 only the name is retrieved. When 0, both name and avatar are retrieved.
### API Reference
* [ISteamFriends->RequestUserInformation](https://partner.steamgames.com/doc/api/ISteamFriends#RequestUserInformation)

# HasAvatarImageLoaded
An [[indirect callback|https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks#indirect-callbacks]] indicating that the AvatarImageLoaded_t callback has stored data.
### Returns
integer: 1 when there is data stored; otherwise 0.
### API Reference
* [ISteamFriends->AvatarImageLoaded_t](https://partner.steamgames.com/doc/api/ISteamFriends#AvatarImageLoaded_t)

# GetAvatarImageLoadedUser
Returns a handle for m_steamID stored from the AvatarImageLoaded_t callback.
HasAvatarImageLoaded must be called prior to calling this function.

Call GetFriendAvatar with the returned user handle to get the image handle
### Returns
integer: The SteamID handle of the user whose avatar loaded.
### API Reference
* [ISteamFriends->AvatarImageLoaded_t](https://partner.steamgames.com/doc/api/ISteamFriends#AvatarImageLoaded_t)

# GetFriendAvatar
Gets the avatar image handle for the given steam id and avatar size.  Avatars come in three sizes.  The Steam API has a command for each size, but this plugin combines them into a single command for simplicity.

When requesting the large avatar, a callback might be started in which case the returned image handle will be -1 and calling code can continue to request the avatar until the command returns something other than -1.

According to the Steamworks documentation:
> This only works for users that the local user knows about. They will automatically know about their friends, people on leaderboards they've requested, or people in the same source as them (Steam group, chat room, lobby, or game server). If they don't know about them then you must call RequestUserInformation to cache the avatar locally.
### Parameters
* integer: _hUserSteamID_ - A steam id handle. Use the current user's handle to get their avatar.  
* integer: _size_ - The avatar size requested.  See below.
```
#constant AVATAR_SMALL	0 // 32x32
#constant AVATAR_MEDIUM	1 // 64x64
#constant AVATAR_LARGE	2 // 128x128
```
### Returns
integer: 0 indicates that no avatar is set and a positive number is an image handle.  Use [LoadImageFromHandle](https://github.com/adambiser/agk-steam-plugin/wiki/General-Commands#loadimagefromhandle) to load the image from the handle.
### API Reference:
* [ISteamFriends->GetSmallFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetSmallFriendAvatar)
* [ISteamFriends->GetMediumFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetMediumFriendAvatar)
* [ISteamFriends->GetLargeFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetLargeFriendAvatar)

# GetFriendCount
Gets the number of users the client knows about who meet a specified criteria.
### Parameters
* integer: _friendFlags_ - The [EFriendFlags|https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags] to use for the call.
### API Reference
* [ISteamFriends->GetFriendCount](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendCount)

# GetFriendByIndex
Gets the Steam ID of the user at the given index.
GetFriendCount must be called prior to this command.
### Parameters
* integer: _index_ - The friend index.
* integer: _friendFlags_ - [EFriendFlags|https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags].  Must match what was used by the GetFriendCount call.
### API Reference
* [ISteamFriends->GetFriendByIndex](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendByIndex)

# GetFriendListJSON
Returns an integer array as JSON that combines the GetFriendCount and GetFriendByIndex calls.
### Parameters
* integer: _friendFlags_ - The [EFriendFlags|https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags] to use for the call.
### Returns
string: An integer array of steam ID handles as a JSON string.
### API Reference
* [ISteamFriends->GetFriendByIndex](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendByIndex)

# GetFriendGamePlayedJSON
Checks if the specified friend is in a game, and gets info about the game if they are.
### Parameters
* integer: _hUserSteamID_ - A steam ID handle
### Returns
string: A string representation of the FriendGameInfo_t data as a type JSON.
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
###API Reference
* [ISteamFriends->GetFriendGamePlayed](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendGamePlayed)

# GetFriendPersonaName
Gets the specified user's persona (display) name.
### Parameters
* integer: _hUserSteamID_ - A steam ID handle
### Returns
string: the user's name.
### API Reference
* [ISteamFriends->GetFriendPersonaName](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendPersonaName)

# GetFriendPersonaState
Gets the current status of the specified user.
### Parameters
* integer: _hUserSteamID_ - A steam ID handle
### Returns
integer: An [EPersonaState](https://partner.steamgames.com/doc/api/ISteamFriends#EPersonaState) value.
### API Reference
* [ISteamFriends->GetFriendPersonaState](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendPersonaState)

# GetFriendRelationship
Gets a relationship to a specified user.
### Parameters
* integer: _hUserSteamID_ - A steam ID handle
### Returns
integer: An [EFriendRelationship](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendRelationship) value.
### API Reference
* [ISteamFriends->GetFriendRelationship](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendRelationship)

# GetFriendSteamLevel
Gets the Steam level of the specified user.

**Note: This will return 0 unless the level has been cached by the API.  Despite how it appears that it should behave, the Steam API does not seem to fire the PersonaStateChange_t callback when Steam levels cache.**
### Parameters
* integer: _hUserSteamID_ - A steam ID handle
### Returns
integer: the user's Steam level or 0 if not loaded.
### API Reference
* [ISteamFriends->GetFriendSteamLevel](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendSteamLevel)

# GetPlayerNickname
Gets the nickname that the current user has set for the specified user.
### Parameters
* integer: _hUserSteamID_ - A steam ID handle
### Returns
string: the player's nickname
### API Reference
* [ISteamFriends->GetPlayerNickname](https://partner.steamgames.com/doc/api/ISteamFriends#GetPlayerNickname)

# HasFriend
Checks if the user meets the specified criteria.
### Parameters
* integer: _hUserSteamID_ - A steam ID handle
* integer: _friendFlags_ - The [EFriendFlags|https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags] to use for the call.
### Returns
integer: 1 when true, 0 when false.
### API Reference
* [ISteamFriends->HasFriend](https://partner.steamgames.com/doc/api/ISteamFriends#HasFriend)
