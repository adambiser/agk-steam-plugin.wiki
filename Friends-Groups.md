### GetFriendsGroupCount() as integer
Gets the number of friends groups (tags) the user has created.
<br>**Returns:**<br>
The number of friends groups for the current user.
<br>**API Reference:**<br>
[ISteamFriends->GetFriendsGroupCount](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendsGroupCount) |

### GetFriendsGroupIDByIndex(index as integer) as integer
Gets the friends group ID for the given index.
<br>**Returns:**<br>
The friends group ID.
<br>**API Reference:**<br>
[ISteamFriends->GetFriendsGroupIDByIndex](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendsGroupIDByIndex)

### GetFriendsGroupMembersCount(friendsGroupID as integer) as integer
Gets the number of friends in a given friends group.
<br>**Returns:**<br>
The number of friends in a friends group.
<br>**API Reference:**<br>
[ISteamFriends->GetFriendsGroupMembersCount](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendsGroupMembersCount)

### GetFriendsGroupMembersListJSON(friendsGroupID as integer) as string
Gets a JSON integer array of SteamID handles of the list of friends in a group.
<br>**Returns:**<br>
An integer array of SteamID handles as a JSON string.

### GetFriendsGroupName(friendsGroupID as integer) as string
Gets the name for the given friends group.
<br>**Returns:**<br>
The name of the friends group.
<br>**API Reference:**<br>
[ISteamFriends->GetFriendsGroupName](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendsGroupName)
