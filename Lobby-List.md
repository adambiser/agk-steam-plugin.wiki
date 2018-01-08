# AddRequestLobbyListDistanceFilter
**Syntax:**<br>
AddRequestLobbyListDistanceFilter([eLobbyDistanceFilter as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyDistanceFilter))
<br>**Description:**<br>
<br>**API Reference:**<br>
[ISteamMatchmaking->AddRequestLobbyListDistanceFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListDistanceFilter)

# AddRequestLobbyListFilterSlotsAvailable
**Syntax:**<br>
AddRequestLobbyListFilterSlotsAvailable(slotsAvailable as integer)
<br>**Description:**<br>
<br>**API Reference:**<br>
[ISteamMatchmaking->AddRequestLobbyListFilterSlotsAvailable](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListFilterSlotsAvailable)

# AddRequestLobbyListNearValueFilter
**Syntax:**<br>
AddRequestLobbyListNearValueFilter(keyToMatch as string, valueToBeCloseTo as integer)
<br>**Description:**<br>
<br>**API Reference:**<br>
[ISteamMatchmaking->AddRequestLobbyListNearValueFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListNearValueFilter)

# AddRequestLobbyListNumericalFilter
**Syntax:**<br>
AddRequestLobbyListNumericalFilter(keyToMatch as string, valueToMatch as integer, [eComparisonType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyComparison))
<br>**Description:**<br>
<br>**API Reference:**<br>
[ISteamMatchmaking->AddRequestLobbyListNumericalFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListNumericalFilter)

# AddRequestLobbyListResultCountFilter
**Syntax:**<br>
AddRequestLobbyListResultCountFilter(maxResults as integer)
<br>**Description:**<br>
<br>**API Reference:**<br>
[ISteamMatchmaking->AddRequestLobbyListResultCountFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListResultCountFilter)

# AddRequestLobbyListStringFilter
**Syntax:**<br>
AddRequestLobbyListStringFilter(keyToMatch as string, valueToMatch as string, [eComparisonType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyComparison))
<br>**Description:**<br>
<br>**API Reference:**<br>
[ISteamMatchmaking->AddRequestLobbyListStringFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListStringFilter)

# RequestLobbyList
; //  LobbyMatchList_t call result.
**Syntax:**<br>
RequestLobbyList() as integer
<br>**Description:**<br>
_[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)_
<br>**Returns:**<br>
1 when the request succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->RequestLobbyList](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RequestLobbyList)

# GetLobbyMatchListCallbackState
**Syntax:**<br>
GetLobbyMatchListCallbackState() as integer
<br>**Description:**<br>
<br>**Returns:**<br>
[A callback state.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#states)

# GetLobbyMatchListCount
**Syntax:**<br>
GetLobbyMatchListCount() as integer
<br>**Description:**<br>
<br>**Returns:**<br>

# GetLobbyByIndex
**Syntax:**<br>
GetLobbyByIndex(index as integer) as integer
<br>**Description:**<br>
<br>**Returns:**<br>
<br>**API Reference:**<br>
[ISteamMatchmaking->GetLobbyByIndex](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyByIndex)
