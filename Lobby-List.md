# AddRequestLobbyListDistanceFilter
**Syntax:**<br>
AddRequestLobbyListDistanceFilter([eLobbyDistanceFilter as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyDistanceFilter))
<br>**Description:**<br>
Sets the physical distance for which we should search for lobbies, this is based on the users IP address and a IP location map on the Steam backend.
<br>**API Reference:**<br>
[ISteamMatchmaking->AddRequestLobbyListDistanceFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListDistanceFilter)

# AddRequestLobbyListFilterSlotsAvailable
**Syntax:**<br>
AddRequestLobbyListFilterSlotsAvailable(slotsAvailable as integer)
<br>**Description:**<br>
Filters to only return lobbies with the specified number of open slots available.
<br>**API Reference:**<br>
[ISteamMatchmaking->AddRequestLobbyListFilterSlotsAvailable](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListFilterSlotsAvailable)

# AddRequestLobbyListNearValueFilter
**Syntax:**<br>
AddRequestLobbyListNearValueFilter(keyToMatch as string, valueToBeCloseTo as integer)
<br>**Description:**<br>
Sorts the results closest to the specified value.
<br>**API Reference:**<br>
[ISteamMatchmaking->AddRequestLobbyListNearValueFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListNearValueFilter)

# AddRequestLobbyListNumericalFilter
**Syntax:**<br>
AddRequestLobbyListNumericalFilter(keyToMatch as string, valueToMatch as integer, [eComparisonType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyComparison))
<br>**Description:**<br>
Adds a numerical comparison filter to the next RequestLobbyList call.
<br>**API Reference:**<br>
[ISteamMatchmaking->AddRequestLobbyListNumericalFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListNumericalFilter)

# AddRequestLobbyListResultCountFilter
**Syntax:**<br>
AddRequestLobbyListResultCountFilter(maxResults as integer)
<br>**Description:**<br>
Sets the maximum number of lobbies to return.
<br>**API Reference:**<br>
[ISteamMatchmaking->AddRequestLobbyListResultCountFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListResultCountFilter)

# AddRequestLobbyListStringFilter
**Syntax:**<br>
AddRequestLobbyListStringFilter(keyToMatch as string, valueToMatch as string, [eComparisonType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyComparison))
<br>**Description:**<br>
Adds a string comparison filter to the next RequestLobbyList call.
<br>**API Reference:**<br>
[ISteamMatchmaking->AddRequestLobbyListStringFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListStringFilter)

# RequestLobbyList
**Syntax:**<br>
RequestLobbyList() as integer
<br>**Description:**<br>
_[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)_

Get a filtered list of relevant lobbies.
<br>**Returns:**<br>
1 when the request succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->RequestLobbyList](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RequestLobbyList)

# GetLobbyMatchListCallbackState
**Syntax:**<br>
GetLobbyMatchListCallbackState() as integer
<br>**Description:**<br>
Returns the state of the RequestLobbyList callback. 
<br>**Returns:**<br>
[A callback state.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#states)

# GetLobbyMatchListCount
**Syntax:**<br>
GetLobbyMatchListCount() as integer
<br>**Description:**<br>
Gets the number of matching lobbies found by the RequestLobbyList call.
<br>**Returns:**<br>
The number of matching lobbies or 0 if requesting the lobby list fails.

# GetLobbyByIndex
**Syntax:**<br>
GetLobbyByIndex(index as integer) as integer
<br>**Description:**<br>
Gets the Steam ID handle of the lobby at the specified index after receiving the RequestLobbyList results.
<br>**Returns:**<br>
A lobby Steam ID handle.
<br>**API Reference:**<br>
[ISteamMatchmaking->GetLobbyByIndex](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyByIndex)