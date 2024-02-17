## Creating an ConsoleLogger and ConsoleConfig

To start, you will need to create a new Instance of an ConsoleLogger:

```javascript
import { ConsoleLogger, ConsoleConfig, FileLogger } from '@fluxbot/better-console'

const log = new ConsoleLogger()
```

But an ConsoleLogger without ConsoleConfig will give you an error, so, you need to create a new ConsoleConfig which looks very similar to an builder:

```javascript
import { ConsoleLogger, ConsoleConfig, FileLogger } from '@fluxbot/better-console'

const Config = new ConsoleConfig()

const log = new ConsoleLogger(Config)
```

* This allows you to create different Loggers ;)

You can also edit 2 parameters with ConsoleConfig:
* FileLogger
* Display

FileLogger is the place where better-console will put all the logs (usually an .log file)

For example:
```javascript
import { ConsoleLogger, ConsoleConfig, FileLogger } from '@fluxbot/better-console'

const Config = new ConsoleConfig()
    .setFileLogger(
        new FileLogger("path/to/log/file")
    )

const log = new ConsoleLogger(Config)
```

Display is how the package will display in the console
The default one is this:
![image](https://github.com/fluxbot-eu/better-console/assets/106913620/f1a2170f-4dcd-4139-a570-2622978e0f92)

But you also can make it you way:
```javascript
import { ConsoleLogger, ConsoleConfig, FileLogger } from '@fluxbot/better-console'

const Config = new ConsoleConfig()
    .setFileLogger(
        new FileLogger("path/to/log/file")
    )
    .setDisplay("default") // {|} {ts} {type} {:} {msgs}

const log = new ConsoleLogger(Config)
```
We will come to variables later ;)

