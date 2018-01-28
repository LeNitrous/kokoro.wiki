Commands are used to instantiate a task. To create a new command, make a new JavaScript file under `commands` directory with the file name being the command's name.

## Example Command
From [example.js](https://github.com/LeNitrous/kokoro/blob/master/commands/example.js)
```js
module.exports = {
    name: 'Example',
    desc: 'Example Command',
    help: 'Example Command',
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

### Permissions
All permissions are based off on discord.js [Permission Flags](https://discord.js.org/#/docs/main/stable/class/Permissions?scrollTo=s-FLAGS).