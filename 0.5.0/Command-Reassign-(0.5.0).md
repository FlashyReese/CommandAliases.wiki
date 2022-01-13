# Command Reassign

When using command mode `COMMAND_REASSIGN`, it will reassign the existing command to a new command name.

## Create a command alias using `COMMAND_REASSIGN`

First, we need to set our command mode to `COMMAND_REASSIGN`.

```json
{
	"commandMode": "COMMAND_REASSIGN"
}
```

Secondly, we define our reassign command object.

```json
{
	"commandMode": "COMMAND_REASSIGN",
	"reassignCommand": {
    }
}
```

Now that we have set our command mode, we can define our new command.

```json
{
	"commandMode": "COMMAND_REASSIGN",
	"reassignCommand": {
		"command": "help"
    }
}
```

Finally, we chose what existing command our new command will reassign to. In this case, I chose the `/help` command.

```json
{
	"commandMode": "COMMAND_REASSIGN",
	"reassignCommand": {
		"command": "help",
		"reassignTo": "minecraft:help"
    }
}
```

**Note:** The `reassignTo` field must not contain any spaces.

## Examples

### Game Mode Command

```json
{
	"commandMode": "COMMAND_REASSIGN",
	"reassignCommand": {
		"command": "gamemode",
		"reassignTo": "gm"
    }
}
```
