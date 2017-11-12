This page is a guide for how to install this particular plugin, but the AGK site has [a complete guide to creating AGK plugins, installing them, and using them](https://www.appgamekit.com/documentation/guides/14_plugins.htm) that you might want to read as well.

# Installing the Plugin
1. Add the Plugin to the AGK IDE. Copy [the SteamPlugin folder from inside the AGKPlugin folder of this project](https://github.com/adambiser/agk-steam-plugin/tree/master/AGKPlugin) into the "Tier 1\Compiler\Plugins" folder where App Game Kit 2 is installed on your system.
2. Copy [the steam_api.dll file from here](https://github.com/adambiser/agk-steam-plugin/tree/master/AGK) into your project folder.
3. Create a steam_appid.txt file in your project folder.  This file should only contain the app id for your game that was assigned by Steamworks. 
4. [Make the steam_api.dll and steam_appid files read only](https://www.wikihow.com/Make-a-File-Read-Only) because the IDE will try to delete them both when your game closes.  This step is only needed for running from the IDE.  Running the project straight from its EXE does not do this.

# Important Notes
* Do not run the AGK IDE from the Steam client!  Doing so will cause the Steam API to find and use the IDE's app id instead of your project's app id.