# General Methods

## Init
Initializes the Steam API.  This method should be called before attempting to do anything else with this plugin.\
**Note**: This calls RequestStats() internally so calling code does not need to do so. The result of the RequestStats call has no effect on the return value.\
**Parameters**: none\
**Returns**: 1 when Steam API initialization succeeds; otherwise 0.

## Shutdown
Shuts down the plugin and frees memory.\
**Parameters**: none\
**Returns**: none

## SteamInitialized
Gets whether the Steam API has been previously initialized.\
**Parameters**: none\
**Returns**: 1 when the Steam API has been initialized successfully; otherwise 0.

## GetAppID
Returns the AppID or 0 if the Steam API has not been not initialized or the AppID cannot be found.\
**Note**: This method is generally just for testing purposes since the app should already know its AppID.\
**Parameters**: none\
**Returns**: The AppID or 0.

## LoggedOn
Checks to see whether the user is logged on to Steam.\
**Parameters**: none\
**Returns**: 1 when the user is logged on to Steam; otherwise 0.

## RunCallbacks
Allows the Steam API calls to handle any new asynchronous results.\
**Parameters**: none\
**Returns**: none

# General User Stats Methods

## RequestStats,I,0,RequestStats,0,0,0,0,0
## StatsInitialized,I,0,StatsInitialized,0,0,0,0,0
## StoreStats,I,0,StoreStats,0,0,0,0,0
## ResetAllStats,I,I,ResetAllStats,0,0,0,0,0
## StatsStored,I,0,StatsStored,0,0,0,0,0
## AchievementStored,I,0,AchievementStored,0,0,0,0,0

# Achievements Methods

## GetNumAchievements,I,0,GetNumAchievements,0,0,0,0,0
## GetAchievementID,S,I,GetAchievementID,0,0,0,0,0
## GetAchievement,I,S,GetAchievement,0,0,0,0,0
## SetAchievement,I,S,SetAchievement,0,0,0,0,0
## ClearAchievement,I,S,ClearAchievement,0,0,0,0,0

# User Stats Methods

## GetStatInt,I,S,GetStatInt,0,0,0,0,0
## GetStatFloat,F,S,GetStatFloat,0,0,0,0,0
## SetStatInt,I,SI,SetStatInt,0,0,0,0,0
## SetStatFloat,I,SF,SetStatFloat,0,0,0,0,0
## UpdateAvgRateStat,I,SFF,UpdateAvgRateStat,0,0,0,0,0
