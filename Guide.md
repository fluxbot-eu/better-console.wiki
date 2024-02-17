## Creating an ConsoleLogger and ConsoleConfig

To start, you will need to create a new Instance of an ConsoleLogger:

```javascript
import { ConsoleLogger, ConsoleConfig, FileLogger } from '@fluxbot/better-console'
// or
const { ConsoleLogger, ConsoleConfig, FileLogger } = require("@fluxbot/better-console")

const log = new ConsoleLogger()
```

But an ConsoleLogger without ConsoleConfig will give you an error, so, you need to create a new ConsoleConfig which looks very similar to an builder:

```javascript
import { ConsoleLogger, ConsoleConfig, FileLogger ...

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
import { ConsoleLogger, ConsoleConfig, FileLogger ...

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
import { ConsoleLogger, ConsoleConfig, FileLogger ...

const Config = new ConsoleConfig()
    .setFileLogger(
        new FileLogger("path/to/log/file")
    )
    .setDisplay("default") // {|} {ts} {type} {:} {msgs}

const log = new ConsoleLogger(Config)
```
We will come to variables later ;)

## Using the logger
To use the logger, you can make a file logger.js or logger.ts where you add the previous code and adding an export in front

Then, you should able to invoke "log" by importing

```javascript
import { log } from "./logger.js"
// or
const { log } = require("./logger.js")
```

better-console has 7 built-in levels for you to use:

```javascript
import { log } from "./logger.js"

log.info("hello world")
log.success("hello world")
log.warn("hello world")
log.startup("hello world")
log.error("hello world")
log.debug("hello world")
log.database("hello world")
```

Which will give with the default display:
![image](https://github.com/fluxbot-eu/better-console/assets/106913620/a1a98bb3-c41b-4707-9ea7-92ed88b6f010)

## Creating Custom levels
To create custom levels, you need to use the `log.custom` function

```javascript
import { log } from "./logger.js"

log.custom()