**User stats must first be requested and finish initializing before these commands can be used.**

## GetNumAchievements
> GetNumAchievements() as integer

Gets the number of achievements for the app.

_This method is generally just for testing purposes since the app should already know what the achievements are._

**Returns:** The number of achievements.

**API Reference:**: [ISteamUserStats->GetNumAchievements](https://partner.steamgames.com/doc/api/ISteamUserStats#GetNumAchievements)

## GetAchievementAPIName
> GetAchievementAPIName(index as integer) as string
> * _index_ - Index of the achievement.  

Gets the achievement ID for the achievement index.

_This method is generally just for testing purposes since the app should already know the achievement IDs._

**Returns:** Gets the 'API name' for an achievement index between 0 and GetNumAchievements.

**API Reference:**: [ISteamUserStats->GetAchievementName](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementName)

## GetAchievementDisplayName
> GetAchievementDisplayName(name as string) as string
> * _name_ - The 'API Name' of the achievement.  

Gets the localized achievement name.

**Returns:** The localized achievement name.

**API Reference:**: [ISteamUserStats->GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

## GetAchievementDisplayDesc
> GetAchievementDisplayDesc(name as string) as string
> * _name_ - The 'API Name' of the achievement.  

Gets the localized achievement description.

**Returns:** The localized achievement description.

**API Reference:**: [ISteamUserStats->GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

## GetAchievementDisplayHidden
> GetAchievementDisplayHidden(name as string) as integer
> * _name_ - The 'API Name' of the achievement.  

Gets whether an achievement is hidden.

**Returns:** 1 when the achievement is hidden, 0 when it is not hidden.

**API Reference:**: [ISteamUserStats->GetAchievementDisplayAttribute](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementDisplayAttribute)

## GetAchievementIcon
> GetAchievementIcon(name as string) as integer
> * _name_ - The 'API Name' of the achievement.  

Gets the achievement icon for the current user's current achievement state.

**Returns:** 0 when no icon is set, -1 when the icon needs to download via callback, or an image handle. [Similar to how avatars work.](Avatars)

**API Reference:**: [ISteamUserStats->GetAchievementIcon](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementIcon)

## GetAchievement
> GetAchievement(name as string) as integer
> * _name_ - The 'API Name' of the achievement.  

Gets whether the user has achieved this achievement.

**Returns:** 1 when the user has achieved this achievement; otherwise 0.

**API Reference:**: [ISteamUserStats->GetAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievement)

## GetAchievementUnlockTime
> GetAchievementUnlockTime(name as string) as integer
> * _name_ - The 'API Name' of the achievement.  

Gets the time at which an achievement was unlocked, if ever.

**Returns:** The unload time in Unix time.

**API Reference:**: [ISteamUserStats->GetAchievementAndUnlockTime](https://partner.steamgames.com/doc/api/ISteamUserStats#GetAchievementAndUnlockTime)

## SetAchievement
> SetAchievement(name as string) as integer
> * _name_ - The 'API Name' of the achievement.  

Gives an achievement to the user.

Call StoreStats afterward to notify the user of the achievement.  Otherwise, they will be notified after the game exits.

**Returns:** 1 when the call succeeds; otherwise 0.

**API Reference:**: [ISteamUserStats->SetAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#SetAchievement)

## IndicateAchievementProgress
> IndicateAchievementProgress(name as string, curProgress as integer, maxProgress as integer) as integer
> * _name_ - The 'API Name' of the achievement.  
> * _curProgress_ - The current progress.  
> * _maxProgress_ - The progress required to unlock the achievement.  

Raises a notification about achievemnt progress for progress stat achievements.
The notification only shows when current progress is less than the max.

SetStat still needs to be used to set the progress stat value.

Steamworks documentation suggests only using this at intervals in the progression rather than every step of the way.
ie: Every 25 wins out of 100.

**Returns:** 1 when the call succeeds; otherwise 0.

**API Reference:**: [ISteamUserStats->IndicateAchievementProgress](https://partner.steamgames.com/doc/api/ISteamUserStats#IndicateAchievementProgress)

## ClearAchievement
> ClearAchievement(name as string) as integer
> * _name_ - The 'API Name' of the achievement.  

Removes an achievement from the user.
Call StoreStats afterward to upload the stats to the server.

_This method is generally just for testing purposes._

**Returns:** int: 1 when the call succeeds; otherwise 0.

**API Reference:**: [ISteamUserStats->ClearAchievement](https://partner.steamgames.com/doc/api/ISteamUserStats#ClearAchievement)

