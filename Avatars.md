## GetFriendAvatar
> GetFriendAvatar(hUserSteamID as integer, size as integer) as integer
> * _hUserSteamID_ - A user Steam ID handle.  
> * _size_ - The size of the avatar to load.  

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

**Returns:** 0 when no avatar is set, -1 when the image needs to be loaded, and a positive number is an image handle.  Use [LoadImageFromHandle](Image-Loading#loadimagefromhandle) to load the image from the handle.

**API Reference:**: [ISteamFriends->GetSmallFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetSmallFriendAvatar), [ISteamFriends->GetMediumFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetMediumFriendAvatar), [ISteamFriends->GetLargeFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetLargeFriendAvatar)

## HasAvatarImageLoaded
> HasAvatarImageLoaded() as integer

Indicates whether the AvatarImageLoaded_t [callback](Callbacks-and-Call-Results#callbacks) has stored data.

**Returns:** 1 when there is data stored; otherwise 0.

**API Reference:**: [ISteamFriends->AvatarImageLoaded_t](https://partner.steamgames.com/doc/api/ISteamFriends#AvatarImageLoaded_t)

## GetAvatarImageLoadedUser
> GetAvatarImageLoadedUser() as integer

Returns a handle for m_steamID stored from the AvatarImageLoaded_t callback.
HasAvatarImageLoaded must be called prior to calling this function.
Call GetFriendAvatar with the returned user handle to get the image handle

**Returns:** The SteamID handle of the user whose avatar loaded.

**API Reference:**: [ISteamFriends->AvatarImageLoaded_t](https://partner.steamgames.com/doc/api/ISteamFriends#AvatarImageLoaded_t)

