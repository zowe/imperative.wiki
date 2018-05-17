Imperative CLI Framework uses [log4js](https://www.npmjs.com/package/log4js) as a framework for logging. Applications that you build using the framework create an instance of [log4js](https://www.npmjs.com/package/log4js) that you can use after you call `Imperative.init()`.

Applications that use the Imperative CLI Framework and the logging API can direct their logs to be written to the same log file that is used by the Imperative CLI Framework or to a custom log file that contains information that is relevant to the application and is isolated from the imperative log files. You can control the log file names to use, the level of logging, and to which log files the data is written using the logging configuration. The level of logging (for example, TRACE, DEBUG, INFO, and so on) are also controllable programmatically.

The initial Imperative CLI Framework configuration document, named `IImperativeConfig`, contains fields named `logging` of type `IImperativeLogsConfig`.  `IImperativeLogsConfig` contains fields to configure `imperativeLogging`, `appLogging`, `consoleLogging`, and `additionalLogging`, that are populated by the logging configuration. When you do not specify values for `imperativeLogging`, `appLogging`, or `consoleLogging` the defualt values for the fields are used.

**Contents**
* [Configure Logging](#configure-logging)
* [Logging Using the Logging API](#logging-using-the-logging-api)
* [Logging When the Logging API is Not Available](#logging-when-the-logging-api-is-not-available)


# Configure Logging
To set up Imperative CLI Framework, configure the following configuration files:   
* `IImperativeLoggingConfig.ts` (Imperative CLI Framework Logging):   
The following example illustrates how to configure the `IImperativeLoggingConfig.ts` configuration file:
``` typescript
  export interface IImperativeLoggingConfig {

    /**
     * Specify a log level name.  An app's logging object is accessible via the
     * Imperative.api.appLogging object.
     *
     * Default will direct log output to
     * ~/.<app-name>/logs/<app-name>.log
     *
     * <app-name> is controlled via "name" setting in IImperativeConfig.
     */
    logFile?: string;

    /**
     * Select a specific log level setting, for example, if a log setting of "fatal"
     * is used, only "fatal" level messages will appear within the log.  However,
     * if "debug" level messages are selected, "debug", "info", "warn", "error",
     * and "fatal" messages will appear within the log.
     *
     * Accepted values are:
     *  trace, debug, info, warn, error, fatal
     *
     * Default:
     *  debug
     */
    level?: string;

    /**
     * "imperative", "app", and "console" are reserved.  Use this field to
     * create additional log API entities.
     * There is no default.  This field is required when defining extra entries,
     * and its content is ignored for predefined loggers (imperative, console, and app loggers)
     */
    apiName?: string;
```
* `IImperativeLogsConfig.ts` (Imperative CLI Framework Logs):   
The following example illustrates how to configure the `IImperativeLogsConfig.ts` configuration file:
``` typescript
   export interface IImperativeLogsConfig {

    /**
     * Use this property to configure imperative logging preferences.  Defaults are provided and this
     * property must only be supplied to override defaults.  See the IImperativeLoggingConfig document for more
     * information.
     */
    imperativeLogging?: IImperativeLoggingConfig;

    /**
     * Use this property to configure your applications logging preferences.  Defaults are provided and this
     * property must only be supplied to override defaults.  See the IImperativeLoggingConfig document for more
     * information.
     */
    appLogging?: IImperativeLoggingConfig;

    /**
     * Use this property to configure additional log files and preferences if needed.
     */
    additionalLogging?: IImperativeLoggingConfig[];

    [key: string]: any;
}
``` 
* `IImperativeConfig.ts` (Imperative CLI Framework Command Line Application Configuration):  
The following example illustrates how to configure your command line application to use Imperative CLI Framework logging:
``` typescript
import {ICommandDefinition} from "../../../cmd";
import {IImperativeProfileConfig} from "./IImperativeProfileConfig"
import {IImperativeLogsConfig} from "./IImperativeLogsConfig";

/**
 * All of the configuration required to set up your Imperative CLI app
 */
export interface IImperativeConfig {
    /**
     * Boolean flag control wheather plugins are enable or disable.
     * This option is assumed to be true by default.
     */
    allowPlugins?: boolean;

    /**
     * A path to a module (javascript file) that will return a complete IImperativeConfig
     * object. If you use this option, anything else you specify in package.json
     * or your manually provided config object (i.e. Imperative.init({...}) will
     * be ignored.
     * Relative to the file that you call Imperative.init() from, unless an absolute path is provided.
     */
    configurationModule?: string;

    /**
     * Array of globs (see npm glob package for details) relative to the file that
     * you call Imperative.init() from.
     * The globs should match modules (javascript files) that contain command definition trees as the default export.
     * Each tree from each matching file will be treated as children of the root command
     * Note: absolute file names will also work
     */
    commandModuleGlobs?: string[];

    /**
     * Rather than using modules, you can provide an array of definition trees of commands
     * that will be treated as children of the root command
     */
    definitions?: ICommandDefinition[];

    /**
     * The description that will be displayed if the user issues your root command
     * (e.g. if your CLI's main command, in the "bin" field of package.json,
     * is "banana", they will see this when they issue "banana --help")
     * Typically, this is an overview description of your CLI as a whole -- it's purpose,
     * syntax, and information the user needs the first time they use your CLI
     */
    rootCommandDescription?: string;

    /**
     * A path to a module that implements the AbstractHelpGenerator.
     * Use this
     */
    customHelpGenerator?: string;
    /**
     *   characters that will be looped through in a progress bar e.g. "\|/-".
     * If you don't specify this, a default spinner will be used.
     */
    progressBarSpinner?: string;

    /**
     * The home directory for your CLI's configuration, logging,
     * extensions, etc.
     *     e.g.  "~"/.myapp"
     *  Required unless you are using a configurationModule
     */
    defaultHome?: string;
    /**
     * An environmental variable name that users of your CLI can use to override the location
     * of their home for your CLI (and thus change the set of configuration, extensions etc. they
     * are accessing)
     * Required unless you are using a configurationModule
     */
    homeEnvVariable?: string;

    /**
     * Identifier of your CLI following the convention of "name" as is required in a package.json.
     *
     * Optional
     *
     * Default: package.json ==> name
     */
    name?: string;

    /**
     * The display name for your CLI, used in messages
     */
    productDisplayName?: string;

    /**
     * Use this property to configure the available profile types for your CLI. The "type" indicates a homogeneous grouping
     * of profiles (think 'category'). The "schema" dictates the structure of this profile type and assists Imperative
     * with validating profile structure (on load) and helps imperative auto-generate profile manipulation commands.
     */
    profiles?: IImperativeProfileConfig[];

    /**
     * Use this property to configure imperative logs, your CLI logs, console logs, and create new logs.
     */
    logging?: IImperativeLogsConfig;

    /**
     * Optional - choose a color that will be used for help headings and other highlighting
     *
     */
    primaryTextColor?: string;

    /**
     * Optional - choose a secondary color that will be used for things like highlighting search results
     * and other rarer
     */
    secondaryTextColor?: string;
}
```

# Logging Using the Logging API
The following examples illustrate how to configure logging using the logging API.

## Log to an Isolated Application Log File
Use the following syntax:    
```typescript
import { Imperative } from "@brightside/imperative";
const appLogger = Imperative.api.appLogger;
appLogger.debug("My debug data");
```
## Log to an Imperative CLI Framework Log File
Use the following syntax:
```typescript
import { Imperative } from "@brightside/imperative";
const imperativeLogger = Imperative.api.imperativeLogger;
imperativeLogger.debug("My debug data");
```
## Log to a Console
Use the following syntax:
```typescript
import { Imperative } from "@brightside/imperative";
const consoleLogger = Imperative.api.consoleLogger;
consoleLogger.debug("My debug data");
```
**Important!**: Use console logging for only debugging purposes. You should remove console logging after you diagnose the problem. We recommend this approach because console logging can become interleaved with JSON output commands that are invoked with `--response-format-json`, which prevents the output from being parsed properly.


# Logging When the Logging API is Not Available
You cannot create the Imperative CLI Framework API object when `Imperative.init()` fails. As a result, you cannot use the Imperative.api logging objects. Optionally, you can use `Imperative.console` to write error messages and issue general debugging messages when `Imperative.init()` fails. The following syntax illustrates the syntax that you can use when `Imperative.init()` fails:       
```typescript
import { Imperative } from "@brightside/imperative";
Imperative.defaultConsole.debug("My debug data");
Imperative.console.debug("My debug data");
```

[logging_config]: 
https://github-isl-01.ca.com/brightside/imperative/blob/master/packages/imperative/src/doc/IImperativeLoggingConfig.ts
[log_config]: https://github-isl-01.ca.com/brightside/imperative/blob/master/packages/imperative/src/doc/IImperativeLogsConfig.ts
[imperative_config]: https://github-isl-01.ca.com/brightside/imperative/blob/master/packages/imperative/src/doc/IImperativeConfig.ts

