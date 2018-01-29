With this bot framework, included are additional methods and objects for administration and configuration.

## `.Bot`

#### `.config`
The config object. See [Configuration](https://github.com/LeNitrous/kokoro-base/wiki/Config).

#### `.commands`
The cached commands object. See [Structure](https://github.com/LeNitrous/kokoro-base/wiki/Structure).

#### `.shutdown()`
Disconnects the bot from discord and terminates the process. Use this if you want to close your bot.

#### `.restart()`
Disconnects the bot and starts a new instance of it while terminating the old process.

**Warning!** This detaches you from your terminal.