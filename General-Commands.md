# Init
Initializes the Steam API.  This method should be called before attempting to do anything else with this plugin.
This also calls RequestStats() internally so calling code does not need to do so. The result of the RequestStats call has no effect on the return value.

**Returns**  
int: 1 when Steam API initialization succeeds; otherwise 0.

**API Reference:** [SteamAPI_Init](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_Init)

# Shutdown
Shuts down the plugin and frees memory.

**API Reference:** [SteamAPI_Shutdown](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_Shutdown)

# SteamInitialized
Gets whether the Steam API is currently initialized.

**Returns**  
int: 1 when the Steam API is initialized; otherwise 0.

# RestartAppIfNecessary
**When used, this command should be called near the beginning of the starting process and should be called before Init.**

Tests to see if the game has been started through the Steam Client.

Effectively serves as a basic DRM by forcing the game to be started by the Steam Client.

**Parameters**  
int: _unOwnAppID_ - This app's sppid.

**Returns**  
int: 1 when a new instance of the game has been started by Steam Client and this instance should close as soon as possible; otherwise 0 when the game is already running from the Steam Client.  0 will also be reported if the steam_appid.txt file exists.

**API Reference:**  [SteamAPI_RestartAppIfNecessary](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_RestartAppIfNecessary)

# GetAppID
_This method is generally just for testing purposes since the app should already know its AppID._

Returns the AppID or 0 if the Steam API has not been not initialized or the AppID cannot be found.

**Returns**  
int: The AppID or 0.

**API Reference:**  [ISteamUtils->GetAppID](https://partner.steamgames.com/doc/api/ISteamUtils#GetAppID)

# LoggedOn
Checks to see whether the user is logged on to Steam.

**Returns**  
int: 1 when the user is logged on; otherwise 0.

**API Reference:**  [ISteamUser->BLoggedOn](https://partner.steamgames.com/doc/api/ISteamUser#BLoggedOn)

# GetPersonaName
Gets the current user's Steam ID.

**Returns**  
string: The current user's Steam ID.

**API Reference:** [ISteamFriends->GetPersonaName](https://partner.steamgames.com/doc/api/ISteamFriends#GetPersonaName)

# GetAvatar
Gets the current user's avatar.

**Parameters**  
int: _size_ - [An avatar size.](https://github.com/adambiser/agk-steam-plugin/wiki/Avatars#avatar-sizes)

**Returns**  
int: [0 when no avatar is set, -1 when the avatar needs to download via callback, or an image handle.](https://github.com/adambiser/agk-steam-plugin/wiki/Avatars)

**API Reference:** [ISteamFriends->GetSmallFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetSmallFriendAvatar), [ISteamFriends->GetMediumFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetMediumFriendAvatar), [ISteamFriends->GetLargeFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetLargeFriendAvatar)

# LoadImageFromHandle
Loads an image from an image handle into a new image ID.

**Parameters**  
int: _handle_ - an image handle

**Returns**  
int: an image ID

# LoadImageFromHandle
Loads an image from an image handle into the given image ID.

**Parameters**  
int: _imageID_ - an image ID  
int: _handle_ - an image handle

# RunCallbacks
Allows asynchronous Steam API calls to handle any new results.
Should be called each frame sync.

**API Reference:**  [SteamAPI_RunCallbacks](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_RunCallbacks)
