## AddRequestLobbyListDistanceFilter
> AddRequestLobbyListDistanceFilter([eLobbyDistanceFilter as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyDistanceFilter))
> * _eLobbyDistanceFilter_ - Specifies the maximum distance.  

Sets the physical distance for which we should search for lobbies, this is based on the users IP address and a IP location map on the Steam backend.

**API Reference:**: [ISteamMatchmaking->AddRequestLobbyListDistanceFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListDistanceFilter), [ISteamMatchmaking->ELobbyDistanceFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyDistanceFilter)

## AddRequestLobbyListFilterSlotsAvailable
> AddRequestLobbyListFilterSlotsAvailable(slotsAvailable as integer)
> * _slotsAvailable_ - The number of open slots that must be open.  

Filters to only return lobbies with the specified number of open slots available.

**API Reference:**: [ISteamMatchmaking->AddRequestLobbyListFilterSlotsAvailable](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListFilterSlotsAvailable)

## AddRequestLobbyListNearValueFilter
> AddRequestLobbyListNearValueFilter(keyToMatch as string, valueToBeCloseTo as integer)
> * _keyToMatch_ - The filter key name to match.  
> * _valueToBeCloseTo_ - The value that lobbies will be sorted on.  

Sorts the results closest to the specified value.

**API Reference:**: [ISteamMatchmaking->AddRequestLobbyListNearValueFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListNearValueFilter)

## AddRequestLobbyListNumericalFilter
> AddRequestLobbyListNumericalFilter(keyToMatch as string, valueToMatch as integer, [eComparisonType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyComparison))
> * _keyToMatch_ - The filter key name to match.  
> * _valueToMatch_ - The number to match.  
> * _eComparisonType_ - The type of comparison to make.  

Adds a numerical comparison filter to the next RequestLobbyList call.

**API Reference:**: [ISteamMatchmaking->AddRequestLobbyListNumericalFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListNumericalFilter), [ISteamMatchmaking->ELobbyComparison](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyComparison)

## AddRequestLobbyListResultCountFilter
> AddRequestLobbyListResultCountFilter(maxResults as integer)
> * _maxResults_ - The maximum number of lobbies to return.  

Sets the maximum number of lobbies to return.

**API Reference:**: [ISteamMatchmaking->AddRequestLobbyListResultCountFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListResultCountFilter)

## AddRequestLobbyListStringFilter
> AddRequestLobbyListStringFilter(keyToMatch as string, valueToMatch as string, [eComparisonType as integer](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyComparison))
> * _keyToMatch_ - The filter key name to match.  
> * _valueToMatch_ - The string to match.  
> * _eComparisonType_ - The type of comparison to make.  

Adds a string comparison filter to the next RequestLobbyList call.

**API Reference:**: [ISteamMatchmaking->AddRequestLobbyListStringFilter](https://partner.steamgames.com/doc/api/ISteamMatchmaking#AddRequestLobbyListStringFilter), [ISteamMatchmaking->ELobbyComparison](https://partner.steamgames.com/doc/api/ISteamMatchmaking#ELobbyComparison)

## RequestLobbyList
> RequestLobbyList() as integer

_[This command is initiates a call result.](Callbacks-and-Call-Results#call-results)_

Get a filtered list of relevant lobbies.

**Returns:** 1 when the request succeeds; otherwise 0.

**API Reference:**: [ISteamMatchmaking->RequestLobbyList](https://partner.steamgames.com/doc/api/ISteamMatchmaking#RequestLobbyList), [ISteamMatchmaking->LobbyMatchList_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyMatchList_t)

## GetLobbyMatchListCallbackState
> GetLobbyMatchListCallbackState() as integer

Returns the state of the RequestLobbyList callback.

**Returns:** [A callback state.](Callbacks-and-Call-Results#states)

## GetLobbyMatchListCount
> GetLobbyMatchListCount() as integer

Gets the number of matching lobbies found by the RequestLobbyList call.

**Returns:** The number of matching lobbies or 0 if requesting the lobby list fails.

## GetLobbyByIndex
> GetLobbyByIndex(index as integer) as integer
> * _index_ - The index of the lobby to get the Steam ID of, from 0 to GetLobbyMatchListCount.  

Gets the Steam ID handle of the lobby at the specified index after receiving the RequestLobbyList results.

**Returns:** A lobby Steam ID handle.

**API Reference:**: [ISteamMatchmaking->GetLobbyByIndex](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyByIndex)

