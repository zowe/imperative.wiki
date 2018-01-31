This document explains how you enable or disable the use of plug-ins in a CLI application that you develop using Imperative CLI Framework. When you want users to have the ability to use in-house or third-party plug-ins with your application, you must enable plug-ins. Changes made

## Plugin Management Facility (PMF)

The PMF maintains plug-ins in a command line interface (CLI) implemented under Imperative CLI Framework. 

When you initialize the CLI, you set a parameter to enable or disable the PMF. The parameter that you set adds a [Plugin Command Group] to your application that allows users to install and manage plug-ins.

## Initialize the Plugin Management Facility (PMF)

The PMF is enabled by default in the `allowPlugins` parameter. You can choose to disable the PMF completely when you do not want to allow plugins in your CLI. If you set `allowPlugins` to false, the PMF is not initialized. 

The following code example illustrates how to disable plug-ins:

```TypeScript
import { Imperative } from 'imperative-cli';

try {
    await Imperative.init({
        definitions: [],
        name: 'cli',

        // allowPlugins is the parameter that turns the PMF on or off.
        // In this scenario, the PMF is completely disabled.
        // Omitting this parameter is the same as specifying allowPlugins: true
        allowPlugins: false
    });

    // Other code...
} catch (e: Error) {
    // Handle error
}
```
[Plugin Command Group]: ./Install%20and%20Configure%20Plugins.md#plugin-command-group
