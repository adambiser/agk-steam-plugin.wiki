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
<br>**Returns:**<br>
0 when no avatar is set, -1 when the image needs to be loaded, and a positive number is an image handle.  Use [LoadImageFromHandle](https://github.com/adambiser/agk-steam-plugin/wiki/Image-Loading#loadimagefromhandle) to load the image from the handle.
<br>**API Reference:**<br>
[ISteamFriends->GetSmallFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetSmallFriendAvatar)<br>
[ISteamFriends->GetMediumFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetMediumFriendAvatar)<br>
[ISteamFriends->GetLargeFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetLargeFriendAvatar)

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