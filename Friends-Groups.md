## GetFriendsGroupCount
> GetFriendsGroupCount() as integer

Gets the number of friends groups (tags) the user has created.

**Returns:** The number of friends groups for the current user.

**API Reference:**: [ISteamFriends->GetFriendsGroupCount](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendsGroupCount)

## GetFriendsGroupIDByIndex
> GetFriendsGroupIDByIndex(index as integer) as integer
> * _index_ - An index between 0 and GetFriendsGroupCount.  

Gets the friends group ID for the given index.

**Returns:** The friends group Steam ID handle.

**API Reference:**: [ISteamFriends->GetFriendsGroupIDByIndex](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendsGroupIDByIndex)

## GetFriendsGroupMembersCount
> GetFriendsGroupMembersCount(hFriendsGroupID as integer) as integer
> * _hFriendsGroupID_ - The friends group ID handle to get the number of friends in.  

Gets the number of friends in a given friends group.

**Returns:** The number of friends in a friends group.

**API Reference:**: [ISteamFriends->GetFriendsGroupMembersCount](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendsGroupMembersCount)

## GetFriendsGroupMembersListJSON
> GetFriendsGroupMembersListJSON(hFriendsGroupID as integer) as string
> * _hFriendsGroupID_ - The friends group ID handle to get the members list of.  

Gets a JSON integer array of SteamID handles of the list of members in a group.

**Returns:** An integer array of Steam ID handles as a JSON string.

## GetFriendsGroupName
> GetFriendsGroupName(hFriendsGroupID as integer) as string
> * _hFriendsGroupID_ - The friends group ID handle to get the name of.  

Gets the name for the given friends group.

**Returns:** The name of the friends group.

**API Reference:**: [ISteamFriends->GetFriendsGroupName](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendsGroupName)

