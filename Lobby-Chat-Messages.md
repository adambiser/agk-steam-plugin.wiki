## HasLobbyChatMessage
> HasLobbyChatMessage() as integer

A chat message for this lobby has been received.
Indicates whether the LobbyChatMsg_t callback has stored data.

**Returns:** 1 when there is data stored; otherwise 0.

**API Reference:**: [ISteamMatchmaking->LobbyChatMsg_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatMsg_t)

## GetLobbyChatMessageUser
> GetLobbyChatMessageUser() as integer

Gets the Steam ID handle of the user who sent this message.

_HasLobbyChatMessage must be called prior to calling this function._

**Returns:** A Steam ID handle.

**API Reference:**: [ISteamMatchmaking->GetLobbyChatEntry](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyChatEntry), [ISteamMatchmaking->LobbyChatMsg_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatMsg_t)

## GetLobbyChatMessageText
> GetLobbyChatMessageText() as string

Gets the chat message that was sent.

_HasLobbyChatMessage must be called prior to calling this function._

**Returns:** The contents of the chat message.

**API Reference:**: [ISteamMatchmaking->GetLobbyChatEntry](https://partner.steamgames.com/doc/api/ISteamMatchmaking#GetLobbyChatEntry), [ISteamMatchmaking->LobbyChatMsg_t](https://partner.steamgames.com/doc/api/ISteamMatchmaking#LobbyChatMsg_t)

## SendLobbyChatMessage
> SendLobbyChatMessage(hLobbySteamID as integer, message as string) as integer
> * _hLobbySteamID_ - The Steam ID handle of the lobby to send the chat message to.  
> * _message_ - The message to send.  

Broadcasts a chat message to the all of the users in the lobby.

**Returns:** 1 when the send succeeds; otherwise 0.

**API Reference:**: [ISteamMatchmaking->SendLobbyChatMessage](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SendLobbyChatMessage)

