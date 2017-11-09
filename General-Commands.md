# Init
Initializes the Steam API.  This method should be called before attempting to do anything else with this plugin.  
This also calls RequestStats() internally so calling code does not need to do so. The result of the RequestStats call has no effect on the return value.

**Returns**  
int: 1 when Steam API initialization succeeds; otherwise 0.

# Shutdown
Shuts down the plugin and frees memory.

# SteamInitialized
Gets whether the Steam API is currently initialized.

**Returns**  
int: 1 when the Steam API is initialized; otherwise 0.

# GetAppID
_This method is generally just for testing purposes since the app should already know its AppID._

Returns the AppID or 0 if the Steam API has not been not initialized or the AppID cannot be found.

**Returns**  
int: The AppID or 0.

# LoggedOn
Checks to see whether the user is logged on to Steam.

**Returns**  
int: 1 when the user is logged on; otherwise 0.

# GetPersonaName
Gets the current user's Steam ID.

**Returns**  
string: The current user's Steam ID.

# RunCallbacks
Allows asynchronous Steam API calls to handle any new results.
Can be called each frame.
