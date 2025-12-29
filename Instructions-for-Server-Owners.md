This page is for owners of Discord servers that want to make their server able to upload levels to Rhythm Café.

# Prerequisites

 - You must have either Administrator or Manage Server permissions in the server, to add the Rhythm Café bot.
 - You must be "Owner" of a Rhythm Café group. You can create a group on your profile page in the "Groups" section.

# Background

 - A **group** is a Rhythm Café concept. A group can have members and publishes levels. All levels in Rhythm Café must be part of a group.
 - A Discord server is connected to a group. Any number of Discord servers can be connected to the same group.
 - Once a Discord server is connected to a group, anyone in the server who can use the "Add level to Rhythm Cafe" message command can add a level using the group, even if they're not a member of the group in Rhythm Café. In this way, a Discord server acts as a proxy for a group.

# How-to

 1. Click [this link][1] to invite the bot to your server.

[1]: https://discord.com/oauth2/authorize?client_id=1394675919351840838&integration_type=0&scope=applications.commands

 2. In the server, run the `/connectgroup` command and follow instructions.

 3. In the server, run the `/viewgroup` command and verify that the group is connected.

 4. By default, all commands in the server are limited to administrators. You will need to change them in Server Settings -> Integrations.

    Here are all the commands, and how they might be typically set. Consider your server's needs when choosing who can use each command. For example, if you only want levels to be posted in a specific channel, you could restrict the "Add to Rhythm Café" command to only that channel.

| Command                        | What it does                                                                                                      | Typical setting                                                               |
|--------------------------------|-------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| Add to Rhythm Café             | Adds a level to Rhythm Café. The person who executes the command must be the person who posted the message.       | All members of the server who should be able to add their own levels          |
| Add to Rhythm Café (delegated) | Similar to the above, but the person who executes the command does not need to be the same as the message poster. | Members of the server who help with level management, e.g. pharmacists in RDL |
| `/connectgroup`                | Sets the connected group of the server.                                                                           | Server owner only                                                                   |
| `/version`                     | Prints the version of the bot.                                                                                    | Whatever you like                                                             |
| `/viewgroup`                   | Prints the connected group of the server.                                                                         | Server admins only                                                                   |
| `/becomeadmin`                 | The person who executes the command becomes an admin of the connected group. | Server admins only


