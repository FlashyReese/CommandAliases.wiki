# Command Redirect NoArg

When using command mode `COMMAND_REDIRECT_NOARG`, it creates a new command alias that redirects to an existing command **without** trailing command arguments. 

## Create a command alias using `COMMAND_REDIRECT_NOARG`

First, we need to set our command mode to `COMMAND_REDIRECT_NOARG`.

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG"
}
```

Secondly, we define our redirect command object.

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
    }
}
```

Now that we have define our redirect command object, we can define our new command.

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "easy"
    }
}
```

Finally, we chose what existing command our new command will redirect to. In this case, I chose the `/difficulty easy` command.

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "easy",
		"redirectTo": "difficulty easy"
    }
}
```

Lets create another one for `/gamemode survival`

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "gm 0",
		"redirectTo": "gamemode survival"
    }
}
```

## Examples

### Time Command

#### Day

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "day",
		"redirectTo": "time set day"
    }
}
```

#### Night

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "night",
		"redirectTo": "time set night"
    }
}
```

### Game Mode Command

#### Survival

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "gm 0",
		"redirectTo": "gamemode survival"
    }
}
```

#### Creative

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "gm 1",
		"redirectTo": "gamemode creative"
    }
}
```

#### Adventure

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "gm 2",
		"redirectTo": "gamemode adventure"
    }
}
```

#### Spectator

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "gm 3",
		"redirectTo": "gamemode spectator"
    }
}
```

### Difficulty Command

#### Peaceful

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "peaceful",
		"redirectTo": "difficulty peaceful"
    }
}
```

#### Easy

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "easy",
		"redirectTo": "difficulty easy"
    }
}
```

#### Normal

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "normal",
		"redirectTo": "difficulty normal"
    }
}
```

#### Hard

```json
{
	"commandMode": "COMMAND_REDIRECT_NOARG",
	"redirectCommand": {
		"command": "hard",
		"redirectTo": "difficulty hard"
    }
}
```