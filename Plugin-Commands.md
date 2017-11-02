# General Methods

## Init
Initializes the Steam API.  This method should be called before attempting to do anything else with this plugin.  
This also calls RequestStats() internally so calling code does not need to do so. The result of the RequestStats call has no effect on the return value.  
**Returns**: 1 when Steam API initialization succeeds; otherwise 0.

## Shutdown
Shuts down the plugin and frees memory.

## SteamInitialized
Gets whether the Steam API has been previously initialized.  
**Returns**: 1 when the Steam API has been initialized successfully; otherwise 0.

## GetAppID
_This method is generally just for testing purposes since the app should already know its AppID._  
Returns the AppID or 0 if the Steam API has not been not initialized or the AppID cannot be found.  
**Returns**: The AppID or 0.

## LoggedOn
Checks to see whether the user is logged on to Steam.  
**Returns**: 1 when the user is logged on; otherwise 0.

## RunCallbacks
Allows asynchronous Steam API calls to handle any new results.
Can be called each frame.

# General User Stats Methods
## RequestStats
**This call is asynchronous.**  
Sends a request for user stats to Steam.
Check StatsInitialized to see when the user stats have been initialized.  
This call is made within Init so AGK code likely will never need to explicitly use this.  
**Returns**: 1 when sending the request succeeds; otherwise 0.  This is not an indication of whether user stats are initialized.  See StatsInitialized.

## StatsInitialized
Checks to see whether user stats have been initialized after a RequestStats call.  
**Returns**: 1 when users stats are initialized; otherwise 0.

## StoreStats
**This call is asynchronous.**  
Stores user stats online.
Check StatsStored to see when user stats have been stored online.  
**Returns**: 1 when sending the request to store user stats succeeds; otherwise 0.

## ResetAllStats
**This call is asynchronous.**  
Resets user stats and optionally all achievements.
Check StatsStored to see when the cleared user stats have been stored online.  
**Parameters**:  
bAchievementsToo: When 1, achievements are also cleared.  
**Returns**: 1 when sending the request to clear user stats succeeds; otherwise 0.

## StatsStored
Checks to see whether user stats have been stored online.  
**Returns**: 1 when users stats have been stored online; otherwise 0.

## AchievementStored
Checks to see whether achievements have been stored online.
StatsStored will also indicate success when this happens.  
**Returns**: 1 when achievements have been stored online; otherwise 0.

# Achievements Methods

## GetNumAchievements,I,0,GetNumAchievements,0,0,0,0,0
**Parameters**: none\
**Returns**: none

## GetAchievementID,S,I,GetAchievementID,0,0,0,0,0
**Parameters**: none\
**Returns**: none

## GetAchievement,I,S,GetAchievement,0,0,0,0,0
**Parameters**: none\
**Returns**: none

## SetAchievement,I,S,SetAchievement,0,0,0,0,0
**Parameters**: none\
**Returns**: none

## ClearAchievement,I,S,ClearAchievement,0,0,0,0,0
**Parameters**: none\
**Returns**: none

# User Stats Methods

## GetStatInt,I,S,GetStatInt,0,0,0,0,0
**Parameters**: none\
**Returns**: none

## GetStatFloat,F,S,GetStatFloat,0,0,0,0,0
**Parameters**: none\
**Returns**: none

## SetStatInt,I,SI,SetStatInt,0,0,0,0,0
**Parameters**: none\
**Returns**: none

## SetStatFloat,I,SF,SetStatFloat,0,0,0,0,0
**Parameters**: none\
**Returns**: none

## UpdateAvgRateStat,I,SFF,UpdateAvgRateStat,0,0,0,0,0
**Parameters**: none\
**Returns**: none
