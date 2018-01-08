# HasLobbyChatMessage
**Syntax:**<br>
HasLobbyChatMessage() as integer
<br>**Description:**<br>
A chat message for this lobby has been received.
Indicates whether the LobbyChatMsg_t callback has stored data.
<br>**Returns:**<br>
1 when there is data stored; otherwise 0.

# GetLobbyChatMessageUser
**Syntax:**<br>
GetLobbyChatMessageUser() as integer
<br>**Description:**<br>
HasLobbyChatMessage must be called prior to calling this function.
Steam ID of the user who sent this message.
<br>**Returns:**<br>
A Steam ID handle.

# GetLobbyChatMessageText
**Syntax:**<br>
GetLobbyChatMessageText() as string
<br>**Description:**<br>
HasLobbyChatMessage must be called prior to calling this function.
The contents of the chat message.
<br>**Returns:**<br>
A string.

# SendLobbyChatMessage
**Syntax:**<br>
SendLobbyChatMessage(hLobbySteamID as integer, msg as string) as integer
<br>**Description:**<br>
Broadcasts a chat message to the all of the users in the lobby.
<br>**Returns:**<br>
1 when the send succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamMatchmaking->SendLobbyChatMessage](https://partner.steamgames.com/doc/api/ISteamMatchmaking#SendLobbyChatMessage)