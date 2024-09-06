## Overwiew

magnetar's commands module allows you to save command prompt commands in a simple json and launch them with a single button press.

## Modifying commands

To modify existing/add new commands you have to find the `commands.json` file located in `%APPDATA%/magnetar/commands/`. If this file doesn't exist for you, you simply need to relaunch magnetar and it will create all those files and directories for you.

To add a new command, you need to understand the structure of the file.

You can find an example `commands.json` file [here]().

As you can see, it consists of the category segments, which have the commands inside them:

```json
"<category name>": [
    {
        "label": "<display name>",
        "command": "<command>",
        "admin": true
    }
]
```

The command itself consists of a label, the command itself and whether magnetar should trigger an UAC prompt (admin permission request) on command execution.

After editing your commands.json file, you simply need to save it, and relaunch magnetar and if you had done everything correctly, you should be able to see your commands there.

If the json has a wrong format, then no commands will be visible, and if a certain command will have a wrong format, it will also be invisible.

## Launching commands

To launch a command from magnetar you simply need to press on the button in the `Commands` page.