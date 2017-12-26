# GetFriendCount
**Syntax:**<br>
GetFriendCount([friendFlags as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)) as integer
<br>**Description:**<br>
Gets the number of users the client knows about who meet a specified criteria.
<br>**API Reference:**<br>
[ISteamFriends->GetFriendCount](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendCount)

# GetFriendByIndex
**Syntax:**<br>
GetFriendByIndex(index as integer, [friendFlags as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)) as integer
<br>**Description:**<br>
Gets the Steam ID handle of the user at the given index.
GetFriendCount must be called prior to this command and the friendFlags value must match.
<br>**API Reference:**<br>
* [ISteamFriends->GetFriendByIndex](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendByIndex)

# GetFriendListJSON
**Syntax:**<br>
GetFriendListJSON([friendFlags as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EFriendFlags)) as string
<br>**Description:**<br>
Returns an integer array as JSON that combines the GetFriendCount and GetFriendByIndex calls.
<br>**Returns:**<br>
An integer array of steam ID handles as a JSON string.
<br>**API Reference:**<br>
[ISteamFriends->GetFriendByIndex](https://partner.steamgames.com/doc/api/ISteamFriends#GetFriendByIndex)
