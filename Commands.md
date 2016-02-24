Commands are contained in standard Node.js modules. Such module should export an object with the following fields. Most of them are informative, are a ripoff of npm's `package.json` (look for its docs if you want to comply) and/or have no incidence in the code except `name`, `main` and those actually used in the `help` command (and others if applicable) if you have it loaded. You can add even more fields than the ones described here, if you want, but those are pretty much the ones you might want to put in there. If you want examples, you can look at the existing commands in the `cmds/` directory, particularly `cmds/test.js`.

## name

The name of the command, the one you wish your users call your command as. If `cmdchar` is set to `!` in the config and `name` is `test`, you should call your command as `!test arguments` in the chat. Shouldn't contain any space or other weird stuff.

## author

This is an object with fields with contact info for the command's programmer. Unlike `package.json`, its not accepting a string yet.

### name

Your name, as it will appear in the help command.

### url

Optional. Your homepage.

### email

Optional. Your email you can be contacted at.

## contributors

Optional. Array of objects (see `author` field) with the contributors to this command. If you modified someone else's command, you can add your name there.

## license

Optional. If you want to pick a different license than the one used in this project, this is here.

## homepage

## version

## description

## usage

## help

## main

This is the function that runs when its called in Discord, takes 5 arguments in this order.

### bot

### message

### argv

### config

### cmds