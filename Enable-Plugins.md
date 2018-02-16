Imperative CLI Framework lets build applications that can integrate with plug-ins. When you enable the plug-ins feature, consumers of your application can develop their own plug-ins or install third-party plugins. Plug-ins are enabled by default in new applications, but you can manually switch the feature on or off.

# Plugin Management Facility (PMF)

The Plugin Management Facility (PMF) manages plug-ins in an Imperative CLI Framework application. 

When you initialize a CLI application, you set a parameter to enable or disable the PMF. The parameter that you set adds a [Plugin Command Group] to your application that allows users to install and manage plug-ins.

# Enable the Plugin Management Facility (PMF)

The PMF is enabled by default in the `allowPlugins` parameter in [ImperativeConfig.ts](https://github-isl-01.ca.com/brightside/imperative-cli/blob/master/packages/imperative/src/doc/IImperativeConfig.ts).

You can choose to disable the PMF completely when you do not want to allow plugins in your CLI. When you set `allowPlugins` to false, the PMF is not initialized.

The following example illustrates how to disable plug-ins in [ImperativeConfig.ts](https://github-isl-01.ca.com/brightside/imperative-cli/blob/master/packages/imperative/src/doc/IImperativeConfig.ts):

```TypeScript
import {ICommandDefinition} from "../../../cmd";
import {IImperativeProfileConfig} from "./IImperativeProfileConfig";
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
```
[Plugin Command Group]: https://github-isl-01.ca.com/brightside/imperative-cli/wiki/Manage-Plugins

[configurationts file in the sample CLI]: https://github-isl-01.ca.com/brightside/imperative-cli/blob/DE343673-PluginInitSecurity/packages/imperative/src/doc/IImperativeConfig.ts