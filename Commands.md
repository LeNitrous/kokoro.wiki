To create a new command, make a new JavaScript file under `commands` directory with the file name being the command's name. To create a new subgroup, make a new directory with the directory's name being the subgroup's name and json file with the subgroup folder's name for metadata. Files and directory names should **never** have a whitespace while file names should **never** have the same name as their subdirectory name to avoid confusion.

## Command Tree Structure
The commands are structured as is:
```
commands
 L example.js
 L subgroup
   L subgroup.json
   L subgroupedcommand.js
```
* You can run a command from the root with `example`
* You can run a command from a subgroup with `subgroup subgroupedcommand`

## Example Command
From [example.js](https://github.com/LeNitrous/kokoro/blob/master/commands/example.js)
```js
module.exports = {
    name: 'Example',
    desc: 'Example Command',
    help" 'Example Command',
    args: [''],
    preq: [''],
    perm: [''],
    run: (bot, msg, args) => {
        msg.channel.send('Hello World!');
    }
}
```

### Command Properties
**Key**|**Value Type**|**Value Description**
:-----:|:-----:|:------
`name`|String|Name to be displayed.
`desc`|String|Description to be displayed.
`help`|String|Full help text to be displayed in "help" command.
`args`|String Array|Arguments to be displayed.
`preq`|String Array|Prerequisites required to run command.
`perm`|String Array|Permissions required to run command.
`run`|Function|The command's run action.

### Run Action
The run action receives 3 arguments:
* `bot` - The bot instance being run
* `msg` - The [Message Object](https://discord.js.org/#/docs/main/stable/class/Message)
* `args` - The arguments in String Array being passed down from a command

## Example Subgroup JSON
```json
{
    "name": "Example Subgroup",
    "desc": "Meaningful description",
    "preq": [],
    "perm": [],
}
```

### Subgroup JSON Properties
**Key**|**Value Type**|**Value Description**
:-----:|:-----:|:------
`name`|String|Name to be displayed.
`desc`|String|Description text to be displayed.
`preq`|String|Parent Prerequisites to inherit to children.
`perm`|String|Parent Permissions to inherit to children.

### Prerequisite Flags
**Prerequisite Flag**|**Description**
:-----:|:------
`DMChatOnly`|Run command only in Direct Messages.
`ServerOnly`|Run command only in Guild Channels.
`BotOwnerOnly`|Run command only for bot owner as defined in `config.js`
`HasElevatedPerms`|Run command only for users who have Permission Flags under `perm`
`ServerOwnerOnly`|Run command only for guild owner.

### Permissions
All permissions are based off on discord.js [Permission Flags](https://discord.js.org/#/docs/main/stable/class/Permissions?scrollTo=s-FLAGS).