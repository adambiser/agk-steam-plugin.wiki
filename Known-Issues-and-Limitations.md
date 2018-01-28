# UTF-8

Tier 1 does not appear to support UTF-8 and this limitation extends to tier 1 plugins.  Characters falling outside of the normal ASCII range do not display correctly.  Methods for which the Steam API returns a UTF-8 string which might not display correctly:
* GetAppName
* GetPersonaName
* GetFriendPersonaName
* GetEnteredGamepadTextInput

# DownloadLeaderboardEntries

The plugin currently limits downloaded leaderboard entries to 10 entries per download request.

# ShowGamepadTextInput

The plugin currently limits the maximum text length (charMax parameter) to 512 characters.