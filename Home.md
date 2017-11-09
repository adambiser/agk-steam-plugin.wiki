# Init/Shutdown

The first thing that needs to be done is to import the plugin into the your project:

`#import_plugin SteamPlugin As Steam`

_Note that all examples will use the custom name of "Steam" instead of "SteamPlugin"._

Once that is done, the Steam API needs to be initialized by calling `Init()`.  It's worth noting that `Init()` also calls `RequestStats()` internally which starts the process of getting the user stats from Steam.

At the end of your program, you should call `Shutdown()` to shut down the Steam API.

# Example
Here's a bare minimum example for using the plugin.
```
#import_plugin SteamPlugin As Steam

if Steam.Init()
	// RequestStats is already called within Init().
	// Wait up to 2 seconds for current user stats to load.
	timeout = Timer() + 2
	while Timer() < timeout
		// Allow callbacks to run.
		Steam.RunCallbacks()
		if Steam.StatsInitialized()
			exit
		endif
		Sleep(100)
	endwhile
	if Steam.StatsInitialized()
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
			if not Steam.GetAchievement("ACH_WIN_ONE_GAME")
				Steam.SetAchievement("ACH_WIN_ONE_GAME")
			endif
			// Store all stats online.
			// Will also notify user of achievement.
			Steam.StoreStats()
		endif
	endif
endif
Steam.Shutdown()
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