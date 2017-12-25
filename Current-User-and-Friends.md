# GetPersonaName
Gets the current user's name.

**API Reference:** [ISteamFriends->GetPersonaName](https://partner.steamgames.com/doc/api/ISteamFriends#GetPersonaName)

# GetSteamID
Gets the current user's SteamID.

**API Reference:** [ISteamUser->GetSteamID](https://partner.steamgames.com/doc/api/ISteamUser#GetSteamID)

# GetSteamID64
Gets the current user's SteamID64 (profile number).

**Parameters**  
int: __hUserSteamID__ - a user SteamID handle

**Returns**  
string: String representation of the 64-bit SteamID64 in base 10 .

# HasPersonaStateChanged
Indicates that the PersonaStateChange_t callback has stored data.

Should be checked using a while loop in order to process all stored data.

Needs to be called before checking GetPersonaStateChangedUser and GetPersonaStateChangedFlags.

**API Reference:** [ISteamFriends->PersonaStateChange_t](https://partner.steamgames.com/doc/api/ISteamFriends#PersonaStateChange_t)

# GetPersonaStateChangedUser
Returns the m_ulSteamID handle for the HasPersonaStateChanged callback.

**API Reference:** [ISteamFriends->PersonaStateChange_t](https://partner.steamgames.com/doc/api/ISteamFriends#PersonaStateChange_t)

# GetPersonaStateChangedFlags
Returns m_nChangeFlags for the HasPersonaStateChanged callback.

**API Reference:** [ISteamFriends->PersonaStateChange_t](https://partner.steamgames.com/doc/api/ISteamFriends#PersonaStateChange_t)

# RequestUserInformation
**API Reference:** [ISteamFriends->RequestUserInformation](https://partner.steamgames.com/doc/api/ISteamFriends#RequestUserInformation)

# HasAvatarImageLoaded
Indicates that the AvatarImageLoaded_t callback has stored data.

Should be checked using a while loop in order to process all stored data.

Needs to be called before checking GetAvatarImageLoadedUser.

**API Reference:** [ISteamFriends->AvatarImageLoaded_t](https://partner.steamgames.com/doc/api/ISteamFriends#AvatarImageLoaded_t)

# GetAvatarImageLoadedUser
Returns the m_steamID handle for the HasAvatarImageLoaded callback.  Call GetFriendAvatar with this user handle to get the image handle

**API Reference:** [ISteamFriends->AvatarImageLoaded_t](https://partner.steamgames.com/doc/api/ISteamFriends#AvatarImageLoaded_t)

# GetFriendAvatar
Gets the avatar image handle for the given steam id and avatar size.  Avatars come in three sizes.  The Steam API has a command for each size, but this plugin combines them into a single command for simplicity.

When requesting the large avatar, a callback might be started in which case the returned image handle will be -1 and calling code can continue to request the avatar until the command returns something other than -1.

According to the Steamworks documentation:
> This only works for users that the local user knows about. They will automatically know about their friends, people on leaderboards they've requested, or people in the same source as them (Steam group, chat room, lobby, or game server). If they don't know about them then you must call RequestUserInformation to cache the avatar locally.

#### Parameters
* int: _hUserSteamID_ - A steam id handle. Use the current user's handle to get their avatar.  
* int: _size_ - The avatar size requested.  See below.
```
#constant AVATAR_SMALL	0 // 32x32
#constant AVATAR_MEDIUM	1 // 64x64
#constant AVATAR_LARGE	2 // 128x128
```

**Returns**  
int: 0 indicates that no avatar is set and a positive number is an image handle.  Use [LoadImageFromHandle](https://github.com/adambiser/agk-steam-plugin/wiki/General-Commands#loadimagefromhandle) to load the image from the handle.

**API Reference:**  
* [ISteamFriends->GetSmallFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetSmallFriendAvatar)
* [ISteamFriends->GetMediumFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetMediumFriendAvatar)
* [ISteamFriends->GetLargeFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetLargeFriendAvatar)

# GetFriendCount
Gets the number of users the client knows about who meet a specified criteria.

**API Reference:** [ISteamFriends->GetFriendCount](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendCount)

# GetFriendByIndex
Gets the Steam ID of the user at the given index.

**API Reference:** [ISteamFriends->GetFriendByIndex](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendByIndex)

# GetFriendListJSON
Returns an integer array as JSON that combines the GetFriendCount and GetFriendByIndex calls.

**Parameters**  
int: _friendFlags__ - The flags to use for both API calls.

**Returns**
string: An integer array of steam ID handles as a JSON string.

# GetFriendGamePlayedJSON


# GetFriendPersonaName
Gets the specified user's persona (display) name.

**API Reference:** [ISteamFriends->GetFriendPersonaName](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendPersonaName)

# GetFriendPersonaState
Gets the current status of the specified user.

**API Reference:** [ISteamFriends->GetFriendPersonaState](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendPersonaState)

# GetFriendRelationship
Gets a relationship to a specified user.

**API Reference:** [ISteamFriends->GetFriendRelationship](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendRelationship)

# GetFriendSteamLevel

**API Reference:** [ISteamFriends->GetFriendSteamLevel](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendSteamLevel)

# GetPlayerNickname

**API Reference:** [ISteamFriends->GetPlayerNickname](https://partner.steamgames.com/doc/api/ISteamFriends#GetPlayerNickname)

# HasFriend

**API Reference:** [ISteamFriends->HasFriend](https://partner.steamgames.com/doc/api/ISteamFriends#HasFriend)
