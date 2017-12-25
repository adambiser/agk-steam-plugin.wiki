# Welcome to the AGK Steam Plugin wiki!

If this is your first time using this plugin, the best thing to do is to [[read about how to install and use it.|Installation and Usage]]

# Command Reference

Most of the commands in this plugin directly correspond to commands within the Steam API.  To make this wiki easier to maintain, these commands will simply link to the Steam API page for further information on how these are used.  This allows the command reference here to focus more on explaining how the plugin **differs** from using the Steam API directly.

## Booleans

Since AGK does not have a boolean variable type, the plugin uses integers where 0 represents false and 1 represents true.

## CSteamID

Since plugins cannot return class instances or have them as parameter values, the plugin maintains an internal array of the CSteamID objects and returns a 1-based index position that the AGK code can use instead.  These index positions are also called **handles** within the command reference.

A CSteamID of 0 represents k_steamIDNil, which is a null and invalid steam ID and is useful for determining the success of some commands.