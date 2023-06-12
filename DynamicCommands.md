# About
DynamicCommands is a collection of classes that makes slash command creation easier.

## Getting started
DynamicCommands allow you to embed command code and slash command info inside the same object with an intuitive way. There's an example of a simple command:

ping.ts
```ts
const pingCommand = new SlashCommand()
	.setName("ping")
	.setDescription("pong?")
	.setExecutable(async (command) => { 
            command.editReply("Pong!")
        })
```

## Structure
DynamicCommands allow creation and use of subcommands and subcommand groups and options

```ts
const avatarDownloadSubcommand = new SlashCommandSubcommand()
	.setName("download")
	.setDescription("download user's avatar").addOptions(
            new SlashCommandUserOption()
                .setName("user")
                .setDescription("User to download avatar")
                .setRequired(true)
        )
	.setExecutable(async (command) => { 
            command.editReply()
        })

const avatarCommand = new SlashCommand()
	.setName("avatar")
	.setDescription("View or download user's avatar").addSubcommands(avatarDownloadSubcommand)
	//.setExecutable(async (command) => { 
        //    command.editReply("Pong!")
        //})
        // Commands with subcommands don't need an executable content.
```