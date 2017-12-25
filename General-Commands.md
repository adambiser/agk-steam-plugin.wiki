# Init
Initializes the Steam API.
This also calls RequestStats() internally so calling code does not need to do so.

**API Reference:** [SteamAPI_Init](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_Init)

# Shutdown
Shuts down the Steam API.

**API Reference:** [SteamAPI_Shutdown](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_Shutdown)

# SteamInitialized
Gets whether the Steam API is currently initialized.

**Returns**  
int: 1 when the Steam API is initialized; otherwise 0.

# RestartAppIfNecessary
Checks if your executable was launched through Steam and relaunches it through Steam if it wasn't.

Effectively serves as a basic DRM by forcing the game to be started by the Steam Client.

**When used, this command should be called near the beginning of the starting process and should be called before Init.**

**API Reference:**  [SteamAPI_RestartAppIfNecessary](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_RestartAppIfNecessary)

# GetAppID
Gets the app's id.

**This method is generally just for testing purposes since the app should already know its AppID.**

**API Reference:**  [ISteamUtils->GetAppID](https://partner.steamgames.com/doc/api/ISteamUtils#GetAppID)

# GetAppName
Gets the name of the given app id.

**This method is part of a restricted interface that can only be used by approved apps.**

**API Reference:**  [ISteamAppList->GetAppName](https://partner.steamgames.com/doc/api/ISteamAppList#GetAppName)

# LoggedOn
Returns whether the user is currently logged in.

**API Reference:**  [ISteamUser->BLoggedOn](https://partner.steamgames.com/doc/api/ISteamUser#BLoggedOn)

# RunCallbacks
Allows all Steam API callbacks some time to process.
Should be called each frame sync.

**API Reference:**  [SteamAPI_RunCallbacks](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_RunCallbacks)

Should be called each frame sync.
