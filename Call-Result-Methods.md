Some Steamworks methods are asynchronous commands that return call result handles.

Use GetCallResultCode to check the status of a call result and DeleteCallResult once the call result has been processed.

## DeleteCallResult
> DeleteCallResult(hCallResult as integer)
> * _hCallResult_ - The call result handle to delete.  

Deletes a [call result](Callbacks-and-Call-Results#call-results) and its data.

## GetCallResultCode
> GetCallResultCode(hCallResult as integer) as integer
> * _hCallResult_ - The call result handle to check.  

Returns the result code of the given [call result](Callbacks-and-Call-Results#call-results).

**Returns:** An EResult code.

**Reference:**  
[steam_api#EResult](https://partner.steamgames.com/doc/api/steam_api#EResult)

