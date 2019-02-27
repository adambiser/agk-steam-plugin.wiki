## Init
> Init() as integer

Initializes the Steam API.  This method should be called before attempting to do anything else with this plugin.
This also calls RequestStats() internally so calling code does not need to do so. The result of the RequestStats call has no effect on the return value.

**Returns:** 1 when Steam API initialization succeeds; otherwise 0.

**API Reference:**: [SteamAPI_Init](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_Init)

## Shutdown
> Shutdown()

Shuts down the plugin and frees memory.

**API Reference:**: [SteamAPI_Shutdown](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_Shutdown)

## SteamInitialized
> SteamInitialized() as integer

Gets whether the Steam API is currently initialized.

**Returns:** 1 when the Steam API is initialized; otherwise 0.

## RestartAppIfNecessary
> RestartAppIfNecessary(ownAppID as integer) as integer
> * _ownAppID_ - The Steam AppID of your game.  

_When used, this command should be called near the beginning of the starting process and should be called before Init._

Tests to see if the game has been started through the Steam Client.  Effectively serves as a basic DRM by forcing the game to be started by the Steam Client.

**Returns:** 1 when a new instance of the game has been started by Steam Client and this instance should close as soon as possible; 
otherwise 0 when the game is already running from the Steam Client.
0 will also be reported if the steam_appid.txt file exists.

**API Reference:**: [SteamAPI_RestartAppIfNecessary](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_RestartAppIfNecessary)

## GetAppID
> GetAppID() as integer

_This method is just for testing purposes since the app should already know its AppID._

Returns the AppID or 0 if the Steam API has not been not initialized or the AppID cannot be found.

**Returns:** The AppID or 0.

**API Reference:**: [ISteamUtils->GetAppID](https://partner.steamgames.com/doc/api/ISteamUtils#GetAppID)

## GetAppName
> GetAppName(appID as integer) as string
> * _appID_ - The AppID to get the name for.  

_This method is part of a restricted interface that can only be used by approved apps._

Returns the app name for the given appid.

**Returns:** The app name or an empty string if the app has not been approved for this function.

**API Reference:**: [ISteamAppList->GetAppName](https://partner.steamgames.com/doc/api/ISteamAppList#GetAppName)

## IsSteamIDValid
> IsSteamIDValid(hSteamID as integer) as integer
> * _hSteamID_ - The Steam ID handle to check.  

Checks to see if a Steam ID handle is valid.

**Returns:** 1 when the Steam ID handle is valid; otherwise 0.

## GetHandleFromSteamID64
> GetHandleFromSteamID64(steamID64 as string) as integer
> * _steamID64_ - A SteamID64 string.  

Returns the handle for the given SteamID64 string.

**Returns:** A Steam ID handle or 0.

## RunCallbacks
> RunCallbacks()

Allows asynchronous Steam API calls to handle any new results.
Should be called each frame sync.

**API Reference:**: [SteamAPI_RunCallbacks](https://partner.steamgames.com/doc/api/steam_api#SteamAPI_RunCallbacks)

## GetCommandLineArgsJSON
> GetCommandLineArgsJSON() as string

Returns the command line arguments.

_Note: This command is not part of the Steam API, but is included as a convenience._

**Returns:** The command line arguments as a JSON string of an array of strings.

## GetSteamPath
> GetSteamPath() as string

Returns the path of the folder containing the Steam client EXE as found in the registry
by reading the value of SteamPath in HKEY_CURRENT_USER\Software\Valve\Steam.
The path may contain slashes instead of backslashes and the trailing slash may or may not be included.

_Note: This command is not part of the Steam API, but is included as a convenience._

**Returns:** The Steam path.

## IsSteamEmulated
> IsSteamEmulated() as integer

Attempts to detect when Steam is being emulated.  Emulation is sometimes used with pirated games, but it can also be used for valid reasons.

_Note: This command is not part of the Steam API, but is included as a convenience._

**Returns:** 1 when Steam emulation is detected, otherwise 0.

## SetFileAttributes
> SetFileAttributes(filename as string, attributes as integer) as integer
> * _filename_ - The name of the file whose attributes are to be set.  
> * _attributes_ - The file attributes to set for the file.  

Sets the attributes of a file.
This is only included to help with development because the AppGameKit IDE deletes Steam files 
in the project folder when the interpreter exits.

**Returns:** 1 if successful; otherwise, 0.

