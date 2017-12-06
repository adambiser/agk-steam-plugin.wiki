Avatars come in three sizes.  The Steam API has a command for each size, but this plugin combines them into a single command for simplicity.

Avatar commands return 0 to indicate that no avatar is set and a positive number as the avatar's image handle.  Use [LoadImageFromHandle](https://github.com/adambiser/agk-steam-plugin/wiki/General-Commands#loadimagefromhandle) to get the image from the handle.

When requesting the large avatar, a callback might be started in which case the returned image handle will be -1 and calling code can continue to request the avatar until the command returns something other than -1.

According to the Steamworks documentation:
> This only works for users that the local user knows about. They will automatically know about their friends, people on leaderboards they've requested, or people in the same source as them (Steam group, chat room, lobby, or game server). If they don't know about them then you must call RequestUserInformation to cache the avatar locally.

Currently this plugin provides no way to call RequestUserInformation.

**API Reference:**  
* [ISteamFriends->GetSmallFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetSmallFriendAvatar)
* [ISteamFriends->GetMediumFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetMediumFriendAvatar)
* [ISteamFriends->GetLargeFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetLargeFriendAvatar)

# Avatar Sizes
```
#constant AVATAR_SMALL	0 // 32x32
#constant AVATAR_MEDIUM	1 // 64x64
#constant AVATAR_LARGE	2 // 128x128
```
