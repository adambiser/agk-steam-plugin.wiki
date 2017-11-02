**User stats must first be requested and finish initializing before these commands can be used.**

# GetNumAchievements
_This method is generally just for testing purposes since the app should already know what the achievements are._

Gets the number of achievements for the app.

**Returns**  
int: The number of achievements.

# GetAchievementID
_This method is generally just for testing purposes since the app should already know the achievement IDs._

**Parameters**  
int: _index_ - 0-based index of the achievement.

**Returns**  
string: The achievement ID.

# GetAchievement
Gets whether the user has achieved this achievement.

**Parameters**  
string: _id_ - The achievement ID.

**Returns**  
int: 1 when the user has achieved this achievement; otherwise 0.

# SetAchievement
Gives an achievement to the user.

Call StoreStats afterward to notify the user of the achievement.  Otherwise, they will be notified after the game exits.

**Parameters**  
string: _id_ - The achievement ID.

**Returns**  
int: 1 when the call succeeds; otherwise 0.

# ClearAchievement
_This method is generally just for testing purposes._

Removes an achievement from the user.

Call StoreStats afterward to send the stats online.

**Parameters**  
string: _id_ - The achievement ID.

**Returns**  
int: 1 when the call succeeds; otherwise 0.