The Steam API uses a lot of asynchronous [callbacks](https://partner.steamgames.com/doc/sdk/api#callbacks) and [callresults](https://partner.steamgames.com/doc/sdk/api#callresults).  This means that just because `RequestStats` (or `Init`) was called doesn't mean that the user stats have actually been initialized by the time the call finishes.  To properly handle callbacks, the `RunCallbacks` method should be called when `Sync`ing to allow the callbacks and callresults some time to run.

Understanding the difference between callbacks and callresults is not needed for using this plugin, but generally speaking, callbacks report when something global has happened for which the application receives notification, such as a friend coming online, and callresults report when information that the application requested has been loaded, such as requesting the top 10 entries on a leaderboard.

Since Tier 1 doesn't allow callbacks to report the same way as they can in C++, so each callback handled by the plugin has a method that reports its state and should be checked each frame.

# Callbacks
Callbacks report when something global has happened for which the application receives notification, such as a friend coming online.

To handle callbacks, the plugin keeps internal lists that accumulate the data reported when callbacks fire.  To process these lists, each callback has a "Has" method to and one or more "Get" methods.  The "Has" method cycles through the stored list and must be called prior to using any of the "Get" methods.  It is possible for a callback to fire multiple times per frame, so a while loop is the best way to check the status of the list and enumerate its data.

## Example
```
while Steam.HasAvatarImageLoaded() // Enumerate any accumulated callback data.
	hSteamID as integer
	hSteamID = Steam.GetAvatarImageLoadedUser()
	// Reload the user's avatar...
endwhile
```

# CallResults
CallResults are asynchronous calls that have a "CallbackState" method to report its current state and several "Get" methods to get the returned data once it reaches its "DONE" state.
## States
The constants below are the values reported by the state methods.
```
#constant STATE_SERVER_ERROR	-2
#constant STATE_CLIENT_ERROR	-1
#constant STATE_IDLE		0
#constant STATE_RUNNING		1
#constant STATE_DONE		2
```
| State | Meaning |
|-------|---------|
| STATE_SERVER_ERROR | The callback finished, but has reported an error. <br/> **Note:** The callback will report this state until an attempt to use it is made again. |
| STATE_CLIENT_ERROR | The callback did not start because of an error in the call. <br/> **Note:** The callback will report this state until an attempt to use it is made again. |
| STATE_IDLE | The callback is not currently doing anything.  This is the initial state.  Start callback processes when they are idle.<br/> **Note:** Be sure to have a flag of some sort indicating whether something needs to be done and what needs to be done with the callback.|
| STATE_RUNNING	| The callback has been started and is running, but has not finished.
| STATE_DONE | The callback has finished and reports success. Treat this state as an event and do anything that needs to be done when the callback succeeds. <br/> **Note:** This state is only reported **one** time before the state returns to STATE_IDLE.

## Example
```
errorReported as integer // Flag so the error is reported once and not each frame.
needToStoreStats as integer // Flag so StoreStats is called only when needed.
do
	// Game logic...
	Sync()
	Steam.RunCallbacks()
	// Nothing else can be done until user stats are loaded.
	if Steam.StatsInitialized()
		// Process StoreStats.
		select Steam.GetStoreStatsCallbackState()
			case STATE_IDLE // Only StoreStats when in this state.
				if needToStoreStats // Flag set by game logic.
					Steam.StoreStats()
				endif
			endcase
			case STATE_RUNNING
				// Don't need to do anything with this state.
			endcase
			case STATE_DONE
				needToStoreStats = 0 // Clear the flag.
				Message("StatsStored: " + str(Steam.StatsStored()))
			endcase
			case STATE_SERVER_ERROR, STATE_CLIENT_ERROR
				// Report the error.
				// Maybe add code to try storing again...
				if not errorReported
					errorReported = 1
					Message("Error storing user stats.")
				endif
			endcase
		endselect
	endif
loop
```