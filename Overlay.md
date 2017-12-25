### ActivateGameOverlay(pchDialog as string)
Activates the Steam Overlay to a specific dialog.  
pchDialog can be: "friends", "community", "players", "settings", "officialgamegroup", "stats", "achievements".
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlay](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlay)

### ActivateGameOverlayInviteDialog(hLobbySteamID as integer)
Activates the Steam Overlay to open the invite dialog. Invitations sent from this dialog will be for the provided lobby.
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlayInviteDialog](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayInviteDialog)

### ActivateGameOverlayToStore(appID as integer, [flag as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EOverlayToStoreFlag))
Activates the Steam Overlay to the Steam store page for the provided app.
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlayToStore](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToStore)

### ActivateGameOverlayToUser(pchDialog as string, hSteamID as integer)
Activates Steam Overlay to a specific dialog.  
pchDialog can be: "steamid", "chat", "jointrade", "stats", "achievements", "friendadd", "friendremove", "friendrequestaccept", "friendrequestignore".
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlayToUser](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToUser)

### ActivateGameOverlayToWebPage(url as string)
Activates Steam Overlay web browser directly to the specified URL.
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlayToWebPage](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToWebPage)