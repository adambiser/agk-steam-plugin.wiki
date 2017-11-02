# Init/Shutdown

The first thing that needs to be done is to import the plugin into the your project:

`#import_plugin SteamPlugin As Steam`

_Note that all examples will use the custom name of "Steam" instead of "SteamPlugin"._

Once that is done, the Steam API needs to be initialized by calling `Init()`.  It's worth noting that `Init()` also calls `RequestStats()` internally which starts the process of getting the user stats from Steam.

At the end of your program, you should call `Shutdown()` to shut down the Steam API.

# Achievements

First they need to be added to your project through the Steamworks site.  After that, they are pretty simple to implement.

`GetAchievement("ID")` - Checks to see whether the user has this achievement.

`SetAchievement("ID")` - Marks the achievement as achieved by the user.

`ClearAchievement("ID")` - Clears the achievement from the user.  Generally this is not useful and is only here for testing purposes.

`StoreStats()` - Call this after using any of the above methods to give the user instant notification of getting an achievement.  Without this call, notifications will be shown after the game is closed.

# User Stats

Again, these first need to be added to your project through the Steamworks site.

`GetStatInt("ID")` - Gets an integer stat value.

`GetStatFloat("ID")` - Gets a float stat value.

`SetStatInt("ID", value)` - Sets an integer stat value.

`SetStatFloat("ID", value)` - Sets a float stat value.

`UpdateAvgRateStat("ID", countForSession, sessionLength)` - Adds to an average rate stat.  Steam is supposed to keep track of averaging things.  Use `GetStatFloat("ID")` to get the value of an average rate state.