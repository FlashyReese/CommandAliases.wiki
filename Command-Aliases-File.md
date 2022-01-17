# Command Aliases File

Command Aliases File will be located in `config/commandaliases.json` it uses the JSON format. 

# Command Aliases Client File (0.5.0 and above)

Command Aliases Client File will be located in `config/commandaliases-client.json` it uses the JSON format. This file works identically as the Command Aliases File, but it will only load the commands client-sided. _**Please use these client-sided commands responsibly, we do not endorse using this in any harmful way.**_


### Creating Command Alias
If you are using Sublime Text, enable Regular Expressions with `Alt+R` and Case sensitive with `Alt+C`. 

Here are the patterns being used for:

- Required Arguments - `\{(?<classTool>\w+)(::(?<method>[\w:]+))?(#(?<variableName>\w+))?(@(?<formattingType>\w+))?}`
- Optional Arguments - `\[(?<classTool>\w+)(::(?<method>[\w:]+))?(#(?<variableName>\w+))?(@(?<formattingType>\w+))?]`