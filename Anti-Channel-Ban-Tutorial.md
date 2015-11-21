## Introduction
The Anti Channel-Ban function is a bit more complicated than the others that's why i gave it a own tutorial.

You will need to change settings in the script's "settings.lua" and you need several new ID's in Teamspeak.

## Getting your Teamspeak Client ready
First of all you should backup your Teamspeak Identities. They are saved in a file in your Teamspeaks configuration folder.

Where this folder is located can be different.

### File where your ID's are saved
 > "%appdata%\TS3Client"

or

> "YourTeamspeakFolder\Config"

### Back up your ID's
To backup your ID's go to your config folder and copy the
> ts3clientui_qt.secrets.conf

file to a save location.

### Create additional new ID's
Start your Teamspeak Client and click on "Settings" > "Identities".

------

Optional: Get a AutoClicker! I would recommend [this](http://fabi.me/en/tools/speed-autoclicker/) one.

------

Now in the ID's Window click on "Add" until you think you have enough different ID's. I use *500* for example.

When you think you have enough the window should look like [this](http://i.imgur.com/86N7mdp.png).

If you **DON'T** have you Teamspeak Client's language set to english, you have to change the prefix in the *settings.lua* file!

####Changing the AmountOfIDS and prefix in the settings
If you have no clue how to find or edit the settings, see [this](https://github.com/Bluscream/NoX/wiki/How-to-edit-Tutorial).

Open your "settings.lua" file and change the line

```lua
AmountOfIDs = 508, -- The amount of Unique Identities you created for the Anti-Channel-Ban.
```

to what the last created it says. in my picture it is "New Idenity_508" so 508 is the amount of troll ID's i have.


------

If you have not english Teamspeak now change the prefix

```lua
IDPrefix = "New identity_", -- The Prefix of created UID's. For example in german its "Neue Identität_".
```

to what you have.

###### Thats it for the preparing.

##Setting up the script

Now in the settings.lua we need to edit the lines

```lua
BanGroups = { 12, 16 }, -- Channel Group ID's that should be detected as "Channel-Ban" groups.
SpamGroups = { 13, 14 }, -- Channel Group ID's that should be detected as "Channel-Anti-Spam" groups.
```

to fit our needs.

###Getting a server's Channel-Bann/Spam Group

Open your Teamspeak Client and connect to the server which has the ban/spam channel group.

Click on "Permissions" > "Channel Groups".

Then in the list on the left side search for the ban group. On my example server it's "not-welcome (8)".

And there i also see a anti channel spam group called "not-write/no-tp (20)"

Then i go on another server and see the group "Channel-Bann (40)" and "No Voice (5)"

So we remove everything else from groups and add the groups to the settings.lua

Now it should look like:

```lua
BanGroups = { 8, 40 }, -- Channel Group ID's that should be detected as "Channel-Ban" groups.
SpamGroups = { 20, 5 }, -- Channel Group ID's that should be detected as "Channel-Anti-Spam" groups.
```

Now restart your client to reload the script and you should not get channel-banned there anymore.

### Troubleshooting

If you get any unwanted behaviour just set the groups to

```lua
BanGroups = { 0 }, -- Channel Group ID's that should be detected as "Channel-Ban" groups.
SpamGroups = { 0 }, -- Channel Group ID's that should be detected as "Channel-Anti-Spam" groups.
```

And wait for the next version where i will add multiple server support.