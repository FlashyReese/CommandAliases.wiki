# Command Redirect

When using command mode `COMMAND_REDIRECT`, it creates a new command alias that redirects to an existing command with trailing command arguments. 

## Create a command alias using `COMMAND_REDIRECT`

First, we need to set our command mode to `COMMAND_REDIRECT`.

```json
{
  	"commandMode": "COMMAND_REDIRECT"
}
```

Now that we have set our command mode, we can define our new command.

```json
{
  	"commandMode": "COMMAND_REDIRECT",
  	"command": "s"
}
```

Finally, we chose what existing command our new command will redirect to. In this case, I chose the `/say` command.

```json
{
  	"commandMode": "COMMAND_REDIRECT",
  	"command": "s",
  	"redirectTo": "say"
}
```

## Examples

### Time Command

```json
{
    "commandMode": "COMMAND_REDIRECT",
    "command": "stime",
    "redirectTo": "time set"
}
```

### Scoreboard Command

```json
{
    "commandMode": "COMMAND_REDIRECT",
    "command": "display",
    "redirectTo": "scoreboard objectives setdisplay"
}
```

