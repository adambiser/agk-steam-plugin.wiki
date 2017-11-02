# Init/Shutdown

The first thing that needs to be done is to import the plugin into the your project:

`#import_plugin SteamPlugin As Steam`

_Note that all examples will use the custom name of "Steam" instead of "SteamPlugin"._

Once that is done, the Steam API needs to be initialized by calling `Init()`.  It's worth noting that `Init()` also calls `RequestStats()` internally which starts the process of getting the user stats from Steam.

At the end of your program, you should call `Shutdown()` to shut down the Steam API.

# Command Reference
  * [General Commands](General-Commands)
  * User Stats Commands
    * [[Request and Store]]
    * [[Achievements]]
    * [[Setters and Getters]]