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

## Launching commands