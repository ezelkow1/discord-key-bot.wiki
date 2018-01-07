Welcome to the discord-key-bot wiki!

# Initial Setup
To build you will need the discordgo package and a working go environment
> go get github.com/bwmarrin/discordgo

You can then do a go build in the repo

You will have to edit the provided conf.json with your own information. You will need a discord app and corresponding bot which you can generate here. Once you have a bot allocated to your application you can find the token under the bot's username
> https://discordapp.com/developers/applications/me

The broadcast channel needs to be the actual discord ID of the channel you want to use. You can find this by enabling the developer options in discord under your user settings-Appearance. Then you can right click on your channel name and copy its ID value

Finally the path to the keys file needs to be an absolute path to where you wish to store the keys database

All of these settings need to be contained with quotes