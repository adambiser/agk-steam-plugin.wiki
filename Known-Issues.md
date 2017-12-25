# UTF-8

Tier 1 does not appear to support UTF-8 and this limitation extends to tier 1 plugins.  Characters falling outside of the normal ASCII range do not display correctly.  Methods for which the Steam API returns a UTF-8 string which might not display correctly:
* GetAppName
* GetPersonaName
* GetFriendPersonaName
