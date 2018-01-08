# Init
**Syntax:**<br>
Init() as integer
<br>**Description:**<br>
Initializes the Steam API.  This method should be called before attempting to do anything else with this plugin.
This also calls RequestStats() internally so calling code does not need to do so. The result of the RequestStats call has no effect on the return value.
<br>**Returns:**<br>
1 when Steam API initialization succeeds; otherwise 0.
<br>**API Reference:**<br>
[SteamAPI_Init](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_Init)

# Shutdown
**Syntax:**<br>
Shutdown()
<br>**Description:**<br>
Shuts down the plugin and frees memory.
<br>**API Reference:**<br>
[SteamAPI_Shutdown](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_Shutdown)

# SteamInitialized
**Syntax:**<br>
SteamInitialized() as integer
<br>**Description:**<br>
Gets whether the Steam API is currently initialized.
<br>**Returns:**<br>
1 when the Steam API is initialized; otherwise 0.

# RestartAppIfNecessary
**Syntax:**<br>
RestartAppIfNecessary(ownAppID as integer) as integer
<br>**Description:**<br>
_When used, this command should be called near the beginning of the starting process and should be called before Init._

Tests to see if the game has been started through the Steam Client.  Effectively serves as a basic DRM by forcing the game to be started by the Steam Client.
<br>**Returns:**<br>
1 when a new instance of the game has been started by Steam Client and this instance should close as soon as possible; otherwise 0 when the game is already running from the Steam Client.  0 will also be reported if the steam_appid.txt file exists.
<br>**API Reference:**<br>
[SteamAPI_RestartAppIfNecessary](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_RestartAppIfNecessary)

# GetAppID
**Syntax:**<br>
GetAppID() as integer
<br>**Description:**<br>
_This method is generally just for testing purposes since the app should already know its AppID._

Returns the AppID or 0 if the Steam API has not been not initialized or the AppID cannot be found.
<br>**Returns:**<br>
The AppID or 0.
<br>**API Reference:**<br>
[ISteamUtils->GetAppID](https://partner.steamgames.com/doc/api/ISteamUtils#GetAppID)

# GetAppName
**Syntax:**<br>
GetAppName(appid as integer) as string
<br>**Description:**<br>
_This method is part of a restricted interface that can only be used by approved apps._

Returns the app name for the given appid.
<br>**Returns:**<br>
The app name or an empty string if the app has not been approved for this function.
<br>**API Reference:**<br>
[ISteamAppList->GetAppName](https://partner.steamgames.com/doc/api/ISteamAppList#GetAppName)

# IsSteamIDValid
**Syntax:**<br>
IsSteamIDValid(hSteamID as integer) as integer
<br>**Description:**<br>
Checks to see if a Steam ID is valid.
<br>**Returns:**<br>
1 when the Steam ID is valid; otherwise 0.

# GetHandleFromSteamID64
**Syntax:**<br>
GetHandleFromSteamID64(steamID64 as string) as integer
<br>**Description:**<br>
Returns the handle for the given SteamID64 string.
<br>**Returns:**<br>
A Steam ID handle or 0.

# RunCallbacks
**Syntax:**<br>
RunCallbacks()
<br>**Description:**<br>
Allows asynchronous Steam API calls to handle any new results.
Should be called each frame sync.
<br>**API Reference:**<br>
[SteamAPI_RunCallbacks](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_RunCallbacks)

# GetCommandLineArgsJSON
**Syntax:**<br>
GetCommandLineArgsJSON() as string
<br>**Description:**<br>
Returns the command line arguments.

_Note: This command is not part of the Steam API, but is included as a convenience._
<br>**Returns:**<br>
The command line arguments as a JSON string of an array of strings.