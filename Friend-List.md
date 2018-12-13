## GetFriendCount
> GetFriendCount([friendFlags as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)) as integer
> * _friendFlags_ - A combined union (binary "or") of one or more EFriendFlags.  

Gets the number of users the client knows about who meet a specified criteria.

**Returns:** The number of users that meet the specified criteria.

**API Reference:**: [ISteamFriends->GetFriendCount](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendCount), [ISteamFriends->EFriendFlags](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)

## GetFriendByIndex
> GetFriendByIndex(index as integer, [friendFlags as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)) as integer
> * _index_ - An index between 0 and GetFriendCount.  
> * _friendFlags_ - A combined union (binary "or") of EFriendFlags. This must be the same value as used in the previous call to GetFriendCount.  

Gets the Steam ID handle of the user at the given index.
GetFriendCount must be called prior to this command and the friendFlags value must match.

**Returns:** A Steam ID handle.

**API Reference:**: [ISteamFriends->GetFriendByIndex](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendByIndex), [ISteamFriends->EFriendFlags](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)

## GetFriendListJSON
> GetFriendListJSON([friendFlags as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)) as string
> * _friendFlags_ - A combined union (binary "or") of EFriendFlags. This must be the same value as used in the previous call to GetFriendCount.  

Returns an integer array as JSON that combines the GetFriendCount and GetFriendByIndex calls.

**Returns:** An integer array of Steam ID handles as a JSON string.

**API Reference:**: [ISteamFriends->GetFriendByIndex](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendByIndex), [ISteamFriends->EFriendFlags](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)

