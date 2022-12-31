Welcome to the Utility Launcher wiki!

The Launcher is configured using a JSON file in the `nml_mods` folder named `NeosUtilityLauncher.json`.  
The JSON file contains a list of application configurations with the key `entries`.  

An application configuration contains following data.
| Key            | Description
|----------------|------------------
|`enabled`| If false, this application configuration will be ignored completely
|`name`| The name of the application
|`command`| The command to execute (i.e. the path to the executable)
|`arguments`| An array of strings representing the command-line arguments
|`killOnExit`| If true, shuts down the application when the game is exited
|`autoRestart`| If true, restarts the application if it dies
|`maxRestarts`| The maximum amount of times `autoRestart` is allowed to restart the application

## Example
> ### Hint
> The JSON format does not normally allow the use of backwards slash characters.  
> To use them anyways, escape them: `\\`
```json
{
  "entries": [
    {
      "enabled": true,
      "name": "Neosoid",

      "command": "C:\\Stuff\\Neosoid.exe",
      "arguments": [
        "4444",
        "pulsoid",
        "00000000-0000-0000-0000-000000000000"
      ],

      "killOnExit": true,
      "autoRestart": true,
      "maxRestarts": 4
    }
  ]
}
```