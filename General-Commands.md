# Init
**API Reference:** [SteamAPI_Init](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_Init)

This also calls RequestStats() internally so calling code does not need to do so.

# Shutdown
**API Reference:** [SteamAPI_Shutdown](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_Shutdown)

# SteamInitialized
Gets whether the Steam API is currently initialized.

**Returns**  
int: 1 when the Steam API is initialized; otherwise 0.

# RestartAppIfNecessary
**API Reference:**  [SteamAPI_RestartAppIfNecessary](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_RestartAppIfNecessary)

**When used, this command should be called near the beginning of the starting process and should be called before Init.**

Effectively serves as a basic DRM by forcing the game to be started by the Steam Client.

# GetAppID
**API Reference:**  [ISteamUtils->GetAppID](https://partner.steamgames.com/doc/api/ISteamUtils#GetAppID)

_This method is generally just for testing purposes since the app should already know its AppID._


# GetAppName
**API Reference:**  [ISteamAppList->GetAppName](https://partner.steamgames.com/doc/api/ISteamAppList#GetAppName)

_This method is part of a restricted interface that can only be used by approved apps._

# LoggedOn
**API Reference:**  [ISteamUser->BLoggedOn](https://partner.steamgames.com/doc/api/ISteamUser#BLoggedOn)

# RunCallbacks
**API Reference:**  [SteamAPI_RunCallbacks](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_RunCallbacks)

Should be called each frame sync.
