Welcome to the HnRPerms wiki!

Uwp's Specification Documents:

What do you do?:

You are going to be constructing all of the following plugins with ALL of the expectations. No exceptions. We suggest you create a github repo for each of the plugins so you can all work together on them. As previously stated in the introduction document, you MUST do the projects one at a time and make it the best it can possibly be.  You will obtain your next project when you finish the one currently there.

Current Project:

HnrPerms:

Really simple permissions plugin where EVERYTHING is customizable through the config files.

Config Files:

Config.yml
Chat.yml
Ranks.yml
Ladder.yml
MySQL.yml
Players.yml

No ranks, chat, ladders, mysql, or config should already be done in the code.  Let us configure everything.

Config.yml has really nothing of value in it.  When you type the command /hnrperms with no arguments, the message that shows up in chat must be configurable in the config.yml.  Please allow multiple lines of config.  This is similar to like a Hub join message where there is a line, a message, then a line.  Allow this to be customized in the config.yml.

Chat.yml has the chat format, the tab format, and the over-head name format for each rank.  Chat format is global and is not per rank.  Please make sure there are variables for %rank% %name% %level% %msg% for each of these tab, chat, rank prefix/suffix, and over-head name.  Rank prefix and suffix is not really in any need of variables.  Just allow us to set these in the config with colors on all of the previously stated things.  PLEASE LET THIS BE COMPATIBLE WITH HNRSQLCORE THAT WILL HAVE THE LEVELS SYSTEM IN IT!!!! JUST MAKE THE VARIABLE NOW SO WE DO NOT HAVE TO RECOMPILE THIS LATER!

Ranks.yml is where you add/remove/rename ranks.  This is also where all of the permissions go per rank.  

Ladder.yml is where all of the ranks in the ranks.yml are listed, however you put them in order of how you do not want them to be overridden.  For example:

<<<Ladder.yml>>>
Ladder:

Default #Rank that all people start with#
Gold #This means gold has all permissions default has#
Emerald #This means emerald has all permissions gold has# etc...
Diamond
Platinum #If a person is a higher rank, ex admin, and they purchase platinum or are /hnrperms addrank <player> platinum, they still have their admin tag but platinum is added to their profile.  So if their admin rank is removed, their rank is reverted to platinum.  The rank they revert to depends on the order in this file.#
YouTube
Twitch
GFX
Builder
Dev
Mentee
Mod
Vet.mod
Admin
Manager
Owner

MySQL.yml has the information for the plugin to connect to the database.

Players.yml has a list of all of the players and their ranks they have been added to.  The MySQL gets its information from this file and puts it into this file if a rank is changed on ONE of the servers in the bungee network.  Meaning, if a rank is changed on one server, it will change for all of the servers this plugin has mysql connection on.

Commands:
(Rank.admin) /hnrperms - Displays the help message for players who have permission to use this
(Rank.admin) /hnrperms setrank <player> <rank> - Sets the specified player to the specified rank
(Rank.admin) /hnrperms addrank <player> <rank> - Adds the specified player to the specified rank (This is for donations and the thing listed in the ladder.yml)
(Rank.admin) /hnrperms removerank <player> <rank> - Removes the specified player from the specified rank

Messages:
For a player who does not have permission “rank.admin”:
&e&lHnRPerms&7&l> &9To use this feature, you must be rank &8(&cADMIN&8)&9!

For a player who types /hnrperms and has permission “rank.admin”:
&e&lHnRPerms&7&l> &a/hnrperms &f- Displays the help menu
&e&lHnRPerms&7&l> &a/hnrperms setrank <player> <rank> &f- Sets the rank of someone
&e&lHnRPerms&7&l> &a/hnrperms addrank <player> <rank> &f- Adds a player to a rank
&e&lHnRPerms&7&l> &a/hnrperms removerank <player> <rank> &f- Removes a player from a rank

For a player who sets a player’s rank:
&e&lHnRPerms&7&l> &9You have set &c<player>&9’s rank to &b<rank>&9!

For a player who has added a player to a rank:
&e&lHnRPerms&7&l> &9You have added &c<player> to &b<rank>&9!

For a player who has removed a player from a rank:
&e&lHnRPerms&7&l> &9You have removed &c<player> from &b<rank>&9!

For a player whose rank has been set:
&e&lHnRPerms&7&l> &9Your rank has been set to &b<rank>&9!

For a player who has been added to a rank:
&e&lHnRPerms&7&l> &9You have been added to &b<rank>&9!

For a player who was removed from a rank:
&e&lHnRPerms&7&l> &9You have been removed from &b<rank>&9!