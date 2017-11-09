The Steam API has a lot of asynchronous callbacks which means that just because `RequestStats()` (or `Init()`) was called doesn't mean that the user stats have actually been initialized when the call finishes.

One way to handle these situations is to set up a loop that calls `RunCallbacks()`, which gives all callbacks a chance to run, and then checks `StatsInitialized()` to see when users stats are loaded.  It would probably be a good idea to give this loop some sort of timeout timer to prevent the app from hanging.

The best way to handle callbacks is to call `RunCallbacks` when you `Sync` and keep track of the state of things.  This allows your game to update itself as information is retrieved from the Steam servers.

### Loop Example
```
// Init also calls RequestStats internally.
if Steam.Init()
	timeout as float
	timeout = Timer() + 2 // Wait no more than 2 seconds.
	while Timer() < timeout
		// Allow callbacks to run.
		Steam.RunCallbacks()
		// Exit the loop when the user stats are ready.
		if Steam.StatsInitialized()
			exit
		endif
		Sleep(100)
	endwhile
endif
```