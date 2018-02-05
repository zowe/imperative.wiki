Logging

# Imperative CLI Framework Logging

Imperative CLI Framework uses [log4js](https://www.npmjs.com/package/log4js) as a framework for logging. Applications that you build using the framework create an instance of [log4js](https://www.npmjs.com/package/log4js) that you can use after you call `Imperative.init()`.

Applications that use the Imperative CLI Framework and the logging API can direct their logs to be written to the same log file that is used by the Imperative CLI Framework or to a custom log file that contains information that is relevant to the application and is isolated from the imperative log files. You can control the log file names to use, the level of logging, and to which log files the data is written using the logging configuration. The level of logging (for example, TRACE, DEBUG, INFO, and so on) are also controllable programmatically.

The initial Imperative CLI Framework configuration document, named `IImperativeConfig`, contains fields named `logging` of type `IImperativeLogsConfig`.  `IImperativeLogsConfig` contains fields to configure `imperativeLogging`, `appLogging`, `consoleLogging`, and `additionalLogging`, that are populated by the logging configuration. When you do not specify values for `imperativeLogging`, `appLogging`, or `consoleLogging` the defualt values for the fields are used.

**Contents**
* [Configure Logging](#configure-logging)
* [Logging Using the Logging API](#logging-using-the-logging-api)
* [Logging When the Logging API is Not Available](#logging-when-the-logging-api-is-not-available)


## Configure Logging
For information about configuring the logging controls, see the following configuration files:
* [Logging Configuration][logging_config]
* [Log Configuration][log_config]
* [Imperative Configuration][imperative_config]


## Logging Using the Logging API
The following examples illustrate how to configure logging using the logging API.

### Log to an Isolated Application Log File
Use the following syntax:    
```typescript
import { Imperative } from "imperative-cli"
const appLogger = Imperative.api.appLogger;
appLogger.debug("My debug data");
```
### Log to an Imperative CLI Framework log File
Use the following syntax:
```typescript
import { Imperative } from "imperative-cli"
const imperativeLogger = Imperative.api.imperativeLogger;
imperativeLogger.debug("My debug data");
```
### Log to a Console
Use the following syntax:
```typescript
import { Imperative } from "imperative-cli"
const consoleLogger = Imperative.api.consoleLogger;
consoleLogger.debug("My debug data");
```
**Important!**: Use console logging for only debugging purposes. You should remove console logging after you diagnose the problem. We recommend this approach because console logging can become interleaved with JSON output commands that are invoked with `--response-format-json`, which prevents the output from being parsed properly.


## Logging When the Logging API is Not Available
You cannot create the Imperative CLI Framework API object when `Imperative.init()` fails. As a result, you cannot use the Imperative.api logging objects. Optionally, you can use `Imperative.console` to write error messages and issue general debugging messages when `Imperative.init()` fails. The following syntax illustrates the syntax that you can use when `Imperative.init()` fails:       
```typescript
import { Imperative } from "imperative-cli"
Imperative.defaultConsole.debug("My debug data");
Imperative.console.debug("My debug data");
```

[logging_config]: 
https://github-isl-01.ca.com/brightside/imperative-cli/blob/master/packages/imperative/src/doc/IImperativeLoggingConfig.ts
[log_config]: https://github-isl-01.ca.com/brightside/imperative-cli/blob/master/packages/imperative/src/doc/IImperativeLogsConfig.ts
[imperative_config]: https://github-isl-01.ca.com/brightside/imperative-cli/blob/master/packages/imperative/src/doc/IImperativeConfig.ts

