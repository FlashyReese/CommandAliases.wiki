# Command Reassign Alias

When using command mode `COMMAND_REASSIGN_AND_ALIAS`, is a combination of command reassignment and command alias.

## Create a command alias using `COMMAND_REASSIGN_AND_ALIAS`

First, we need to set our command mode to `COMMAND_REASSIGN_AND_ALIAS`.

```json
{
	"commandMode": "COMMAND_REASSIGN_AND_ALIAS"
}
```

Now that we have set our command mode, we can define our new command.

```json
{
	"commandMode": "COMMAND_REASSIGN_AND_ALIAS",
	"reassignCommand": {
		"command": "help"
	}
}
```

After that, we chose what existing command our new command will reassign to. In this case, I chose the `/help` command.

```json
{
	"commandMode": "COMMAND_REASSIGN_AND_ALIAS",
	"reassignCommand": {
		"command": "help",
		"reassignTo": "minecraft:help"
	}
}
```

**Note:** The `reassignTo` field must not contain any spaces.

```json
{
	"commandMode": "COMMAND_REASSIGN_AND_ALIAS",
	"reassignCommand": {
		"command": "help",
		"reassignTo": "minecraft:help"
	},
	"aliasCommand": {
		"command": "help",
		"execution": [
			{
				"command": "minecraft:help",
				"type": "CLIENT"
			}
		],
		"message": "/c - Changes gamemode to creative\n/s - Changes gamemode to survival"
	}
}
```

## Examples

None at the moment.