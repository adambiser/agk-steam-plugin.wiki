**User stats must first be requested and finish initializing before these commands can be used.**

# GetNumAchievements
_This method is generally just for testing purposes since the app should already know what the achievements are._

Gets the number of achievements for the app.

**Returns**  
int: The number of achievements.

**API Reference:** [ISteamUserStats->GetNumAchievements](https://partner.steamgames.com/doc/api/ISteamUserStats#GetNumAchievements)

# GetAchievementID
_This method is generally just for testing purposes since the app should already know the achievement IDs._

**Parameters**  
int: _index_ - 0-based index of the achievement.

**Returns**  
string: The achievement ID.

**API Reference:** [ISteamUserStats->GetAchievementName](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementName)

# GetAchievementDisplayName
Gets the localized achievement name.

**Parameters**  
string: _id_ - The achievement ID.

**Returns**  
string: the localized achievement name

**API Reference:** [ISteamUserStats->GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

# GetAchievementDisplayDesc
Gets the localized achievement description.

**Parameters**  
string: _id_ - The achievement ID.

**Returns**  
string: the localized achievement description

**API Reference:** [ISteamUserStats->GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

# GetAchievementDisplayHidden
Gets whether an achievement is hidden

**Parameters**  
string: _id_ - The achievement ID.

**Returns**  
int: 1 indicates that the achievement is hidden, 0 indicates that it is not hidden.

**API Reference:** [ISteamUserStats->GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

# GetAchievementIcon
Gets the achievement icon for the current user's current achievement state.

**Parameters**  
string: _id_ - The achievement ID.

**Returns**  
int: 0 when no icon is set, -1 when the icon needs to download via callback, or an image handle. [Similar to how avatars work.](https://github.com/adambiser/agk-steam-plugin/wiki/Avatars)

**API Reference:** [ISteamUserStats->GetAchievementIcon](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementIcon)

# GetAchievement
Gets whether the user has achieved this achievement.

**Parameters**  
string: _id_ - The achievement ID.

**Returns**  
int: 1 when the user has achieved this achievement; otherwise 0.

**API Reference:** [ISteamUserStats->GetAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievement)

# GetAchievementUnlockTime
Gets the time at which an achievement was unlocked, if ever.

**Parameters**  
string: _id_ - The achievement ID.

**Returns**  
int: The unload time in Unix time.

**API Reference:** [ISteamUserStats->GetAchievementAndUnlockTime](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementAndUnlockTime)

# SetAchievement
Gives an achievement to the user.

Call StoreStats afterward to notify the user of the achievement.  Otherwise, they will be notified after the game exits.

**Parameters**  
string: _id_ - The achievement ID.

**Returns**  
int: 1 when the call succeeds; otherwise 0.

**API Reference:** [ISteamUserStats->SetAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#SetAchievement)

# IndicateAchievementProgress
Raises a notification about achievemnt progress for progress stat achievements.
The notification only shows when current progress is less than the max.

SetStat still needs to be used to set the progress stat value.

Steamworks documentation suggests only using this at intervals in the progression rather than every step of the way.  
ie: Every 25 wins out of 100.

**Parameters**  
string: _id_ - The achievement ID.  
int: _curProgress_ - The current progress toward the achievement.  
int: _maxProgress_ - The maximum progress for this achievement.

**Returns**  
int: 1 when the call succeeds; otherwise 0.

**API Reference:** [ISteamUserStats->IndicateAchievementProgress](https://partner.steamgames.com/doc/api/ISteamUserStats#IndicateAchievementProgress)

# ClearAchievement
_This method is generally just for testing purposes._

Removes an achievement from the user.

Call StoreStats afterward to send the stats online.

**Parameters**  
string: _id_ - The achievement ID.

**Returns**  
int: 1 when the call succeeds; otherwise 0.

**API Reference:** [ISteamUserStats->ClearAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#ClearAchievement)
