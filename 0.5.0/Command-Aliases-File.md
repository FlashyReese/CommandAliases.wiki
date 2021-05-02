# Command Aliases File

Command Aliases File will be located in `config/commandaliases.json` it uses the JSON format. 


### Creating Command Alias
If you are using Sublime Text, enable Regular Expressions with `Alt+R` and Case sensitive with `Alt+C`. 

Here are the patterns being used for:

- Required Arguments - `\{(?<classTool>\w+)(::(?<method>[\w:]+))?(#(?<variableName>\w+))?(@(?<formattingType>\w+))?}`
- Optional Arguments - `\[(?<classTool>\w+)(::(?<method>[\w:]+))?(#(?<variableName>\w+))?(@(?<formattingType>\w+))?]`