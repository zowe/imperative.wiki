An application that you build with Imperative CLI Framework can have the ability to accept plug-ins. If you enable the plug-ins feature, consumers of your application can develop their own plug-ins with the Imperative CLI Framework or install third-party plugins. Plug-ins are enabled by default in a new application, but you can manually switch the feature on or off.

## Plugin Management Facility (PMF)

The Plugin Management Facility (PMF) is responsible for managing plug-ins in a command line interface (CLI) implemented under Imperative CLI Framework. 

When you initialize a CLI application, you set a parameter to enable or disable the PMF. The parameter that you set adds a [Plugin Command Group] to your application that allows users to install and manage plug-ins.

## Enable the Plugin Management Facility (PMF)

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
[Plugin Command Group]: https://github-isl-01.ca.com/brightside/imperative-cli/wiki/Manage-Plugins
