# IsGameOverlayActive
**Syntax:**<br>
IsGameOverlayActive() as integer
<br>**Description:**<br>
Gets whether the Steam Overlay has been activated or deactivated.
<br>**Returns:**<br>
1 when the Steam overlay is active and 0 when it is not.

# ActivateGameOverlay
**Syntax:**<br>
ActivateGameOverlay(pchDialog as string)
<br>**Description:**<br>
Activates the Steam Overlay to a specific dialog.  
pchDialog can be: "friends", "community", "players", "settings", "officialgamegroup", "stats", "achievements".
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlay](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlay)

# ActivateGameOverlayInviteDialog
**Syntax:**<br>
ActivateGameOverlayInviteDialog(hLobbySteamID as integer)
<br>**Description:**<br>
Activates the Steam Overlay to open the invite dialog. Invitations sent from this dialog will be for the provided lobby.
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlayInviteDialog](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayInviteDialog)

# ActivateGameOverlayToStore
**Syntax:**<br>
ActivateGameOverlayToStore(appID as integer, [flag as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EOverlayToStoreFlag))
<br>**Description:**<br>
Activates the Steam Overlay to the Steam store page for the provided app.
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlayToStore](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToStore)

# ActivateGameOverlayToUser
**Syntax:**<br>
ActivateGameOverlayToUser(pchDialog as string, hSteamID as integer)
<br>**Description:**<br>
Activates Steam Overlay to a specific dialog.  
pchDialog can be: "steamid", "chat", "jointrade", "stats", "achievements", "friendadd", "friendremove", "friendrequestaccept", "friendrequestignore".
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlayToUser](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToUser)

# ActivateGameOverlayToWebPage
**Syntax:**<br>
ActivateGameOverlayToWebPage(url as string)
<br>**Description:**<br>
Activates Steam Overlay web browser directly to the specified URL.
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlayToWebPage](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToWebPage)