# GetPersonaName
**Syntax:**<br>
GetPersonaName() as string
<br>**Description:**<br>
Gets the current users persona (display) name.
<br>**Returns:**<br>
the name
<br>**API Reference:**<br>
[ISteamFriends->GetPersonaName](https://partner.steamgames.com/doc/api/ISteamFriends#GetPersonaName)

# GetSteamID
**Syntax:**<br>
GetSteamID() as integer
<br>**Description:**<br>
Gets the Steam ID handle of the account currently logged into the Steam client.
<br>**Returns:**<br>
the SteamID handle
<br>**API Reference:**<br>
[ISteamUser->GetSteamID](https://partner.steamgames.com/doc/api/ISteamUser#GetSteamID)

# GetSteamID64
**Syntax:**<br>
GetSteamID64(hUserSteamID as integer) as string
<br>**Description:**<br>
Gets the current user's SteamID64 (profile number).
<br>**Returns:**<br>
string representation of the 64-bit SteamID64 in base 10.

# HasPersonaStateChanged
**Syntax:**<br>
HasPersonaStateChanged() as integer
<br>**Description:**<br>
Indicates whether the PersonaStateChange_t [[callback|https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#callbacks]] has stored data.
<br>**Returns:**<br>
1 when there is data stored; otherwise 0.
<br>**API Reference:**<br>
[ISteamFriends->PersonaStateChange_t](https://partner.steamgames.com/doc/api/ISteamFriends#PersonaStateChange_t)

# GetPersonaStateChangedUser
**Syntax:**<br>
GetPersonaStateChangedUser() as integer
<br>**Description:**<br>
Returns a handle for m_ulSteamID stored from the PersonaStateChange_t callback.
HasPersonaStateChanged must be called prior to calling this function.
<br>**Returns:**<br>
The SteamID handle of the user whose persona state changed
<br>**API Reference:**<br>
[ISteamFriends->PersonaStateChange_t](https://partner.steamgames.com/doc/api/ISteamFriends#PersonaStateChange_t)

# GetPersonaStateChangedFlags
**Syntax:**<br>
GetPersonaStateChangedFlags() as integer
<br>**Description:**<br>
Returns m_nChangeFlags stored from the PersonaStateChange_t callback.
HasPersonaStateChanged must be called prior to calling this function.
<br>**Returns:**<br>
[EPersonaChange](https://partner.steamgames.com/doc/api/ISteamFriends#EPersonaChange) flag values.
<br>**API Reference:**<br>
[ISteamFriends->PersonaStateChange_t](https://partner.steamgames.com/doc/api/ISteamFriends#PersonaStateChange_t)

# RequestUserInformation
**Syntax:**<br>
RequestUserInformation(hUserSteamID as integer, requireNameOnly as integer) as integer
<br>**Description:**<br>
Requests the persona name and optionally the avatar of a specified user (when requireNameOnly is 0).
<br>**Returns:**<br>
1 when the user data needs to be loaded and will be reported by the PersonaStateChange_t callback.  0 when the user data is already loaded.
<br>**API Reference:**<br>
[ISteamFriends->RequestUserInformation](https://partner.steamgames.com/doc/api/ISteamFriends#RequestUserInformation)

# HasAvatarImageLoaded
**Syntax:**<br>
HasAvatarImageLoaded() as integer
<br>**Description:**<br>
Indicates whether the AvatarImageLoaded_t [[callback|https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#callbacks]] has stored data.
<br>**Returns:**<br>
1 when there is data stored; otherwise 0.
<br>**API Reference:**<br>
[ISteamFriends->AvatarImageLoaded_t](https://partner.steamgames.com/doc/api/ISteamFriends#AvatarImageLoaded_t)

# GetAvatarImageLoadedUser
**Syntax:**<br>
GetAvatarImageLoadedUser() as integer
<br>**Description:**<br>
Returns a handle for m_steamID stored from the AvatarImageLoaded_t callback.
HasAvatarImageLoaded must be called prior to calling this function.
Call GetFriendAvatar with the returned user handle to get the image handle
<br>**Returns:**<br>
The SteamID handle of the user whose avatar loaded.
<br>**API Reference:**<br>
[ISteamFriends->AvatarImageLoaded_t](https://partner.steamgames.com/doc/api/ISteamFriends#AvatarImageLoaded_t)

# GetFriendAvatar
**Syntax:**<br>
GetFriendAvatar(hUserSteamID as integer, size as integer) as integer
<br>**Description:**<br>
Gets the avatar image handle for the given steam id and avatar size.  Avatars come in three sizes.  The Steam API has a command for each size, but this plugin combines them into a single command for simplicity.

If the avatar has not been cached, the returned image handle will be -1.  HasAvatarImageLoaded will report when a user's avatar has loaded and GetFriendAvatar can be called again to retrieve it.

According to the Steamworks documentation:
> This only works for users that the local user knows about. They will automatically know about their friends, people on leaderboards they've requested, or people in the same source as them (Steam group, chat room, lobby, or game server). If they don't know about them then you must call RequestUserInformation to cache the avatar locally.

Values for the size parameter:
```
#constant AVATAR_SMALL	0 // 32x32
#constant AVATAR_MEDIUM	1 // 64x64
#constant AVATAR_LARGE	2 // 128x128
```
**Returns:**<br>
0 when no avatar is set, -1 when the image needs to be loaded, and a positive number is an image handle.  Use [LoadImageFromHandle](https://github.com/adambiser/agk-steam-plugin/wiki/Image-Loading#loadimagefromhandle) to load the image from the handle.
<br>**API Reference:**<br>
[ISteamFriends->GetSmallFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetSmallFriendAvatar)<br>
[ISteamFriends->GetMediumFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetMediumFriendAvatar)<br>
[ISteamFriends->GetLargeFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetLargeFriendAvatar)

# GetFriendCount
**Syntax:**<br>
GetFriendCount([friendFlags as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)) as integer
<br>**Description:**<br>
Gets the number of users the client knows about who meet a specified criteria.
<br>**API Reference:**<br>
[ISteamFriends->GetFriendCount](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendCount)

# GetFriendByIndex
**Syntax:**<br>
GetFriendByIndex(index as integer, [friendFlags as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)) as integer
<br>**Description:**<br>
Gets the Steam ID handle of the user at the given index.
GetFriendCount must be called prior to this command and the friendFlags value must match.
<br>**API Reference:**<br>
* [ISteamFriends->GetFriendByIndex](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendByIndex)

# GetFriendListJSON
**Syntax:**<br>
GetFriendListJSON([friendFlags as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)) as string
<br>**Description:**<br>
Returns an integer array as JSON that combines the GetFriendCount and GetFriendByIndex calls.
<br>**Returns:**<br>
An integer array of steam ID handles as a JSON string.
<br>**API Reference:**<br>
[ISteamFriends->GetFriendByIndex](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendByIndex)

# GetFriendGamePlayedJSON
**Syntax:**<br>
GetFriendGamePlayedJSON(hUserSteamID as integer) as string
<br>**Description:**<br>
Checks if the specified friend is in a game, and gets info about the game if they are.
<br>**Returns:**<br>
A string representation of the FriendGameInfo_t data as a type JSON.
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
<br>**API Reference:**<br>
[ISteamFriends->GetFriendGamePlayed](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendGamePlayed)

# GetFriendPersonaName
**Syntax:**<br>
GetFriendPersonaName(hUserSteamID as integer) as string
<br>**Description:**<br>
Gets the specified user's persona (display) name.
<br>**Returns:**<br>
the user's name.
<br>**API Reference:**<br>
[ISteamFriends->GetFriendPersonaName](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendPersonaName)

# GetFriendPersonaState
**Syntax:**<br>
GetFriendPersonaState(hUserSteamID as integer) as integer
<br>**Description:**<br>
Gets the current status of the specified user.
<br>**Returns:**<br>
An [EPersonaState](https://partner.steamgames.com/doc/api/ISteamFriends#EPersonaState) value.
<br>**API Reference:**<br>
[ISteamFriends->GetFriendPersonaState](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendPersonaState)

# GetFriendRelationship
**Syntax:**<br>
GetFriendRelationship(hUserSteamID as integer) as integer
<br>**Description:**<br>
Gets a relationship to a specified user.
<br>**Returns:**<br>
An [EFriendRelationship](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendRelationship) value.
<br>**API Reference:**<br>
[ISteamFriends->GetFriendRelationship](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendRelationship)

# GetFriendSteamLevel
**Syntax:**<br>
GetFriendSteamLevel(hUserSteamID as integer) as integer
<br>**Description:**<br>
Gets the Steam level of the specified user.

_This will return 0 unless the level has been cached by the API.  Despite how it appears that it should behave, the Steam API does not seem to fire the PersonaStateChange_t callback when Steam levels cache._
<br>**Returns:**<br>
the user's Steam level or 0 if not loaded.
<br>**API Reference:**<br>
[ISteamFriends->GetFriendSteamLevel](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendSteamLevel)

# GetPlayerNickname
**Syntax:**<br>
GetPlayerNickname(hUserSteamID as integer) as string
<br>**Description:**<br>
Gets the nickname that the current user has set for the specified user.
<br>**Returns:**<br>
the player's nickname
<br>**API Reference:**<br>
[ISteamFriends->GetPlayerNickname](https://partner.steamgames.com/doc/api/ISteamFriends#GetPlayerNickname)

# HasFriend
**Syntax:**<br>
HasFriend(hUserSteamID as integer, [friendFlags as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)) as integer
<br>**Description:**<br>
Checks if the user meets the specified criteria.
<br>**Returns:**<br>
1 when true, 0 when false.
<br>**API Reference:**<br>
[ISteamFriends->HasFriend](https://partner.steamgames.com/doc/api/ISteamFriends#HasFriend)
