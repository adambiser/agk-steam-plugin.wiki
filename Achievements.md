**User stats must first be requested and finish initializing before these commands can be used.**

### GetNumAchievements() as integer
_This method is generally just for testing purposes since the app should already know what the achievements are._

Gets the number of achievements for the app.
<br>**Returns:**<br>
The number of achievements.
<br>**API Reference:**<br>
[ISteamUserStats->GetNumAchievements](https://partner.steamgames.com/doc/api/ISteamUserStats#GetNumAchievements)

### GetAchievementID(index as integer) as string
_This method is generally just for testing purposes since the app should already know the achievement IDs._
<br>**Returns:**<br>
The achievement ID.
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievementName](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementName)

### GetAchievementDisplayName(id as string) as string
Gets the localized achievement name.
<br>**Returns:**<br>
The localized achievement name.
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

### GetAchievementDisplayDesc(id as string) as string
Gets the localized achievement description.
<br>**Returns:**<br>
The localized achievement description.
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

### GetAchievementDisplayHidden(id as string) as integer
Gets whether an achievement is hidden.
<br>**Returns:**<br>
1 when the achievement is hidden, 0 when it is not hidden.
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

### GetAchievementIcon(id as string) as integer
Gets the achievement icon for the current user's current achievement state.
<br>**Returns:**<br>
0 when no icon is set, -1 when the icon needs to download via callback, or an image handle. [Similar to how avatars work.](https://github.com/adambiser/agk-steam-plugin/wiki/Avatars)
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievementIcon](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementIcon)

### GetAchievement(id as string) as integer
Gets whether the user has achieved this achievement.
<br>**Returns:**<br>
1 when the user has achieved this achievement; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievement)

### GetAchievementUnlockTime(id as string) as integer
Gets the time at which an achievement was unlocked, if ever.
<br>**Returns:**<br>
The unload time in Unix time.
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievementAndUnlockTime](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementAndUnlockTime)

### SetAchievement(id as string) as integer
Gives an achievement to the user.

Call StoreStats afterward to notify the user of the achievement.  Otherwise, they will be notified after the game exits.
<br>**Returns:**<br>
1 when the call succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->SetAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#SetAchievement)

### IndicateAchievementProgress(id as string, curProgress as integer, maxProgress as integer) as integer
Raises a notification about achievemnt progress for progress stat achievements.
The notification only shows when current progress is less than the max.

SetStat still needs to be used to set the progress stat value.

Steamworks documentation suggests only using this at intervals in the progression rather than every step of the way.  
ie: Every 25 wins out of 100.
<br>**Returns:**<br>
1 when the call succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->IndicateAchievementProgress](https://partner.steamgames.com/doc/api/ISteamUserStats#IndicateAchievementProgress)

### ClearAchievement(id as string) as integer
_This method is generally just for testing purposes._

Removes an achievement from the user.
Call StoreStats afterward to upload the stats to the server.
<br>**Returns:**<br>
int: 1 when the call succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->ClearAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#ClearAchievement)
