To create a new command, make a new JavaScript file under `commands` directory with the file name being the command's name. To create a new subgroup, make a new directory with the directory's name being the subgroup's name. Files and directory names should never have a whitespace.

## Command Tree Structure
The commands are structured as is:
```
commands
 L example.js
 L subgroup
   L subgroupedcommand.js
```
* You can run a command from the root with `example`
* You can run a command from a subgroup with `subgroup subgroupedcommand.js`

## Example Command
From [example.js](https://github.com/LeNitrous/kokoro/blob/master/commands/example.js)
```js
module.exports = {
    help: 'Example Command',
    args: ['pong', 'pang'],
    preq: ['DMChatOnly', 'ServerOnly', 'BotOwnerOnly', 'HasElevatedPerms', 'ServerOwnerOnly'],
    perm: ["MANAGE_CHANNELS"],
    run: (bot, msg, args) => {
        msg.channel.send('Hello World!');
    }
}
```

### Command Properties
**Key**|**Value Type**|**Value Description**
:-----:|:-----:|:------
`help`|String|Help text to be displayed.
`args`|String Array|Arguments to be displayed.
`preq`|String Array|Prerequisites required to run command.
`perm`|String Array|Permissions required to run command. Uses discord.js [Permission Flags](https://discord.js.org/#/docs/main/stable/class/Permissions?scrollTo=s-FLAGS).
`run`|Function|The command's run action.

### Prerequisite Flags
**Prerequisite Flag**|**Description**
:-----:|:------
`DMChatOnly`|Run command only in Direct Messages.
`ServerOnly`|Run command only in Guild Channels.
`BotOwnerOnly`|Run command only for bot owner as defined in `config.js`
`HasElevatedPerms`|Run command only for users who have Permission Flags under `perm`
`ServerOwnerOnly`|Run command only for guild owner.

### Run Action
The run action receives 3 arguments:
* `bot` - The bot instance being run
* `msg` - The [Message Object](https://discord.js.org/#/docs/main/stable/class/Message)
* `args` - The arguments in String Array being passed down from a command