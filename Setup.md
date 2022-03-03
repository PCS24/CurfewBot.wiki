# Quick Start
_WIP_

# Detailed Reference

## Target Roles
"Target roles" refers to roles that will be specifically changed by the bot during lockdowns. By default, the @everyone role will always be affected (`View Channels` will be disabled in the role settings). When you add roles to the list of target roles, those roles will be affected in the same way. Individual channel permissions for roles will still be affected if `View Channel(s)` is enabled, unless the role is added to the ignored roles list. The target roles list specifically relates to _server-wide_ role permissions. This is recommended for any "Member" or "Verified" roles in your server, or other roles that grant most of your members permissions.

### `/config target-roles list`
_Lists the roles in the target roles list._

### `/config target-roles add (role: Role)`
_Adds a role to the target roles list._

### `/config target-roles remove (role: Role)`
_Removes a role from the target roles list._


## Ignored Roles
"Ignored roles" refers to roles whose _channel-specific_ permissions overwrites will not be affected by lockdowns. This does _not_ relate to server-wide permissions for the roles. By default, all overwrites which have `View Channel(s)` enabled will be switched during lockdowns; adding a role to the ignored roles list will prevent this behavior for overwrites for that particular role, in all channels.


### `/config ignored-roles list`
_Lists the roles in the ignored roles list._

### `/config ignored-roles add (role: Role)`
_Adds a role to the ignored roles list._

### `/config ignored-roles remove (role: Role)`
_Removes a role from the ignored roles list._


## Ignored Channels
"Ignored channels" refers to channels whose overwrites will not be affected at all during lockdowns. This means channels added to this list may be visible to server members while the server is locked down. Note that while this command is often used for text channels, it can work for _any_ kind of channel; this includes voice channels, stage channels, announcement channels, etc. This also includes _categories_, but adding a category to the ignored channels list will not directly affect the channels within the category (only the overwrites of the category itself, which the channels may or may not inherit depending on whether they are "synced").

### `/config ignored-channels list`
_Lists the roles in the ignored channels list._

### `/config ignored-channels ignore (channel: Channel | Category)`
_Adds a role to the ignored channels list._

### `/config ignored-channels unignore (role: Channel | Category)`
_Removes a role from the ignored channels list._


## Ignore Neutral Overwrites
By default, CurfewBot will not edit channel overwrites for `View Channel(s)` if they are set to neutral. If your permissions system is configured neatly, this should not be an issue. Otherwise, you can disable this behavior to force the bot to set all overwrites to False for `View Channel(s)` in each channel.

### `/config ignore-neutral-overwrites`
_Toggles whether or not neutral overwrites are ignored._


## Logging
CurfewBot has the ability to log lockdown and reopen events to a log channel, which includes report files that may be useful if something goes wrong. 

### `/config logs setchannel (channel: Text Channel)`
_Sets the log channel to the provided channel. Logs will still not be posted unless logging is enabled._

### `/config logs toggle`
_Toggles whether logs are enabled. Logs will still not be posted unless a log channel is set._

### `/config logs get`
_Displays the current logging settings._


## Synced Calendar
The usage of the synced calendar is part of the main purpose of the bot. If this option is enabled, the bot will aut
lock down and reopen your server according to the school calendar and schedule. The bot is aware of special occasions (such as holidays or half days) and adjusts or removes the lockdown intervals accordingly. This behavior is _disabled by default_ so that you can enable it once everything else is configured.

### `/config calendar toggle`
_Toggles whether the bot will use the automatic lockdown system for your server._

### `/config calendar get`
_Displays the current calendar settings._