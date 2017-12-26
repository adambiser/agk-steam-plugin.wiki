**User stats must first be requested and finish initializing before these commands can be used.**

# GetNumAchievements
**Syntax:**<br>
GetNumAchievements() as integer
<br>**Description:**<br>
_This method is generally just for testing purposes since the app should already know what the achievements are._

Gets the number of achievements for the app.
<br>**Returns:**<br>
The number of achievements.
<br>**API Reference:**<br>
[ISteamUserStats->GetNumAchievements](https://partner.steamgames.com/doc/api/ISteamUserStats#GetNumAchievements)

# GetAchievementID
**Syntax:**<br>
GetAchievementID(index as integer) as string
<br>**Description:**<br>
_This method is generally just for testing purposes since the app should already know the achievement IDs._

Gets the achievement ID for the achievement index.
<br>**Returns:**<br>
The achievement ID.
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievementName](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementName)

# GetAchievementDisplayName
**Syntax:**<br>
GetAchievementDisplayName(id as string) as string
<br>**Description:**<br>
Gets the localized achievement name.
<br>**Returns:**<br>
The localized achievement name.
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

# GetAchievementDisplayDesc
**Syntax:**<br>
GetAchievementDisplayDesc(id as string) as string
<br>**Description:**<br>
Gets the localized achievement description.
<br>**Returns:**<br>
The localized achievement description.
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

# GetAchievementDisplayHidden
**Syntax:**<br>
GetAchievementDisplayHidden(id as string) as integer
<br>**Description:**<br>
Gets whether an achievement is hidden.
<br>**Returns:**<br>
1 when the achievement is hidden, 0 when it is not hidden.
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

# GetAchievementIcon
**Syntax:**<br>
GetAchievementIcon(id as string) as integer
<br>**Description:**<br>
Gets the achievement icon for the current user's current achievement state.
<br>**Returns:**<br>
0 when no icon is set, -1 when the icon needs to download via callback, or an image handle. [Similar to how avatars work.](https://github.com/adambiser/agk-steam-plugin/wiki/Avatars)
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievementIcon](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementIcon)

# GetAchievement
**Syntax:**<br>
GetAchievement(id as string) as integer
<br>**Description:**<br>
Gets whether the user has achieved this achievement.
<br>**Returns:**<br>
1 when the user has achieved this achievement; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievement)

# GetAchievementUnlockTime
**Syntax:**<br>
GetAchievementUnlockTime(id as string) as integer
<br>**Description:**<br>
Gets the time at which an achievement was unlocked, if ever.
<br>**Returns:**<br>
The unload time in Unix time.
<br>**API Reference:**<br>
[ISteamUserStats->GetAchievementAndUnlockTime](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementAndUnlockTime)

# SetAchievement
**Syntax:**<br>
SetAchievement(id as string) as integer
<br>**Description:**<br>
Gives an achievement to the user.

Call StoreStats afterward to notify the user of the achievement.  Otherwise, they will be notified after the game exits.
<br>**Returns:**<br>
1 when the call succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->SetAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#SetAchievement)

# IndicateAchievementProgress
**Syntax:**<br>
IndicateAchievementProgress(id as string, curProgress as integer, maxProgress as integer) as integer
<br>**Description:**<br>
Raises a notification about achievemnt progress for progress stat achievements.
The notification only shows when current progress is less than the max.

SetStat still needs to be used to set the progress stat value.

Steamworks documentation suggests only using this at intervals in the progression rather than every step of the way.  
ie: Every 25 wins out of 100.
<br>**Returns:**<br>
1 when the call succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->IndicateAchievementProgress](https://partner.steamgames.com/doc/api/ISteamUserStats#IndicateAchievementProgress)

# ClearAchievement
**Syntax:**<br>
ClearAchievement(id as string) as integer
<br>**Description:**<br>
_This method is generally just for testing purposes._

Removes an achievement from the user.
Call StoreStats afterward to upload the stats to the server.
<br>**Returns:**<br>
int: 1 when the call succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->ClearAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#ClearAchievement)
