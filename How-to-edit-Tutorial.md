Just open the "settings.lua" file with your favorite editor and use it to set everything up.

`		active = true, -- Enable the script.`
		`debug = false, -- The script show debug messages.`
		`failsave = false, -- If the antichannelban is not working as intended set this to true and try again.`
		`slowmode = false, -- If this is enabled the script will not instantly reconnect when you get a channel ban group, only after you also got kicked. (Enable only this or auto_slowmode)`
		`capture_profile = "", -- You can reconnect with a non-default Capture Profile when channel banned, usefull for screaming.`
		`channelswitch = true, -- Checks if the client is really in the channel where it got banned from and if not auto-switchs to that channel.`
		`auto_slowmode = true, -- A Timer based detection if you reconnected to much in a to short time. [BETA] (Enable only this or auto_slowmode)`
		`IDPrefix = "New identity_", -- The Prefix of created UID's. For example in german its "Neue Identität_".`
		`AmountOfIDs = 508, -- The amount of Unique Identities you created for the Anti-Channel-Ban.`
		`BanGroups = { 12, 16 }, -- Channel Group ID's that should be detected as "Channel-Ban" groups.`
		`SpamGroups = { 13, 14 }, -- Channel Group ID's that should be detected as "Channel-Anti-Spam" groups.`
		`antikick = {`
			`channel = true, -- Auto rejoin when you get kicked from a channel.`
			`server = true, -- Auto reconnect when you get kicked from the server.`
		`},`

As reference you can also check [this](https://github.com/Bluscream/NoX/blob/master/settings.lua).