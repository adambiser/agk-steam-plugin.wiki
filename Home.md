# Installing the Plugin
1. Add the Plugin to the AGK IDE. Copy [the SteamPlugin folder from inside the AGKPlugin folder of this project](https://github.com/adambiser/agk-steam-plugin/tree/master/AGKPlugin) into the "Tier 1\Compiler\Plugins" folder where App Game Kit 2 is installed on your system.
2. Copy [the steam_api.dll file from here](https://github.com/adambiser/agk-steam-plugin/tree/master/AGK) into your project folder.
3. Create a steam_appid.txt file in your project folder.  This file should only contain the app id for your game that was assigned by Steamworks. 
4. [Make the steam_api.dll and steam_appid files read only](https://www.wikihow.com/Make-a-File-Read-Only) because the IDE will try to delete them both when your game closes.  This step is only needed for running from the IDE.  Running the project straight from its EXE does not do this.

The AGK site has [a complete guide to creating, installing, and using AGK plugins](https://www.appgamekit.com/documentation/guides/14_plugins.htm) that you might find useful if you're new to them.

# Important!
**Do not run the AGK IDE from the Steam client!**  
Doing so will cause the Steam API to find and use the IDE's app id instead of your project's app id.

# Using the Plugin

The first thing that needs to be done is to import the plugin into the your project:

`#import_plugin SteamPlugin As Steam`

Once that is done, the Steam API needs to be initialized by calling `Init()`.  It's worth noting that `Init()` also calls `RequestStats()` internally which starts the process of getting the user stats from Steam.

At the end of your program, you should call `Shutdown()` to shut down the Steam API.

## Example
Here's a bare minimum example for using the plugin.
```
#import_plugin SteamPlugin As Steam

// RequestStats is already called within Init().
Steam.Init()
didStuff as integer
do
	Sync()
	Steam.RunCallbacks()
	if Steam.StatsInitialized()
		if not didStuff
			didStuff = 1
			GiveWinAndAchievement()
		endif
	endif
loop
Steam.Shutdown()

Function GiveWinAndAchievement()
	// Give the user a win.
	numGames as integer
	numWins as integer
	numGames = Steam.GetStatInt("NumGames")
	numWins = Steam.GetStatInt("NumWins")
	// GetStatInt will set the error flag if there's a problem.
	if GetErrorOccurred()
		Message("ERROR: " + GetLastError())
	else
		inc numGames
		inc numWins
		Steam.SetStatInt("NumGames", numGames)
		Steam.SetStatInt("NumWins", numWins)
		// Give the win one game achievement.
		Steam.SetAchievement("ACH_WIN_ONE_GAME")
		// Store all stats online.
		// Will also notify user of achievement.
		Steam.StoreStats()
	endif
EndFunction
```

# Command Reference
  * [General Commands](General-Commands)
  * User Stats Commands
    * [[Request and Store]]
    * [[Achievements]]
    * [[Setters and Getters]]
  * Leaderboard Commands
    * [[Find Leaderboard]]
    * [[Uploading Scores]]
    * [[Downloading Entries]]