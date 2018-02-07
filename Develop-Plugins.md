You can develop plug-ins for an application that is built on the Imperative CLI Framework to add new functionality. Plug-ins add functionality to a CLI application in the form of new command groups, commands, actions, objects, and options. We provide best practices and examples in this section to help you start developing plug-ins:
* [The Plugin Management Facility (PMF)]
* [Plugin Code Structure]
* [Get Started with the Sample Plugin]

**Important!** We recommend that you develop plug-ins in TypeScript. The Imperative CLI Framework and the code examples that we provide are written in TypeScript. Alternatively, you can develop plug-ins in JavaScript. Regardless of the language you develop with, the architecture that you define must be robust and plug-ins must be well structured.

## The Plugin Management Facility (PMF)

The Plugin Management Facility (PMF) is the mechanism that Imperative CLI Framework uses to maintain and validate plug-ins in an application. It is important to understand this mechanism before you develop Imperative CLI Framework plug-ins. 

### How Plug-in Validation Works
When a user installs an Imperative CLI Framework plug-in to an application (see [Manage Plugins]), the PMF registers the plug-in in a file named `plugins.json`. The PMF processes the `plugins.json` file and performs validation every time a user issues a command (which initializes the CLI) in the application. 

When the CLI is initialized, the PMF verifies that the structure of each plug-in is correct and that plug-in commands do not conflict with existing functionality or with other plug-ins. The PMF presents error messages during validation when a plug-in does not integrate with existing functionality. 

**Important!** Validation does NOT occur when you run a `cli plugin install` command to install the plug-in. You must validate your plug-in manually after an install to ensure that it integrates with a CLI.

### How to Validate your Plug-in Manually 
After you install a plug-in to a CLI application, we recommend that you issue the following command to run validation against your plug-in:
`cli plugin validate pluginName`

The command response provides you with details or error messages about how your plug-in integrates with the application. To avoid conflicts during plug-in validation, meet the requirements listed in Plug-in Code Structure.

## Required Structural Interface for a Plug-in

The PMF (located in [IPluginMain.ts](https://github-isl-01.ca.com/brightside/imperative-cli/blob/master/packages/plugins/src/doc/IPluginMain.ts)) enforces the following interface requirements on every plug-in:

```TypeScript
import { ICommandDefinition } from 'imperative-cli';

/**
 * Expected interface methods implemented on the Main
 * class. In a TypeScript plugin, it could be specified
 * as `export class Main implements PluginMain`. Nothing
 * is enforcing this though.
 */
export interface IPluginMain {
    /**
     * The init function returns a command tree definition
     * representing the set of commands implemented by the plugin.
     *
     * The init function must be defined by a plugin.
     * The existence of the init function is confirmed and its
     * returned command tree is validated both when a plugin is
     * installed, and when its base CLI's command tree is created.
     *
     * @returns {ICommandDefinition[]}
     *   The command tree definition for the plugin.
     */
    init: () => ICommandDefinition[];

    /**
     * The compatibleBaseCliVersion public variable contains an NPM semantic
     * versioning comparator string that identifies the version(s) of the base CLI
     * with which the plugin is compatible. For a description of this string see:
     *     https://www.npmjs.com/package/semver
     *
     * The compatibleBaseCliVersion variable must be defined by a plugin.
     * The existence of the compatibleBaseCliVersion variable is confirmed
     * both when a plugin is installed, and when its base CLI's command tree
     * is created.
     */
    readonly compatibleBaseCliVersion: string;
}

/**
 * This allows a class typed as IPluginConstructor to be
 * initialized with the `new` keyword and that it will be
 * of type IPluginMain.
 */
export interface IPluginConstructor {
    new (): IPluginMain;
}


/**
 * The format of the package root file. This is what needs
 * to be provided when require(plugin) is performed.
 */
export interface IPluginRequire {
    /**
     * The main plugin class
     */
    Main: IPluginConstructor;
}
```


## Develop a Plug-in Command Tree

You develop your plug-in in a file named `package.json` so that the PMF can identify your plug-in. When a user installs your plug-in, the commands you define are loaded into `plugins.json` in the application.

### Plug-in Code Structure

Before you begin development, review the basic code structure of an Imperative CLI Framework plug-in. Ensure that your code follows a well-defined structure so that the plug-in does not interfere with existing CLI functionality. 

**Important!** Every plug-in installed in an Imperative CLI Framework application increases the load time of the application. Consider the size and complexity of your plug-ins during development to minimize load times.

The following are required in your plug-in code:

- The name of the plug-in command groups do not conflict with existing command group names in the application.
- The plug-in commands have a `description` property.
- The plug-in commands have a `handler` property.

* A class named `Main` that implements `IPluginMain`.

* A method named `init`. This method returns a JSON definition object containing the plugin command-tree structure. The init function must return an array of command group definitions, representing the set of groups and commands that the plug-in provides. 

* A method named `healthCheck`. This method returns a Boolean status that shows the health-check status of the plugin. 


### Example Plug-in Code (TypeScript)

The following code example shows a basic sample plug-in written in TypeScript. Alternatively you can see examples in our [Sample Plug-in GitHub Repository](https://github-isl-01.ca.com/brightside/imperative-plugins). The examples includes the required pieces of code that we listed under Plug-in Code Structure:

```TypeScript
import { SamplePlugin } from './sample-plugin';
import { IPluginMain, ICommandDefinition } from 'imperative-cli';
import chalk from 'chalk';
import {join} from "path";

export class Main implements IPluginMain {
  constructor(){
    console.log(chalk.magentaBright('Constructed the test-plugin'));
  }

  // what version of our base CLI does this plugin require?
  readonly compatibleBaseCliVersion = "^1.0.0";

  /**
   * This function is required by the IPluginMain interface for plugin created for CLI built on top of the Imperative framework.
   * Init function is automatically being called when plugin is installed.
   * @return {IcommandDefinition[]} array of command definitions to be added to the command group in the CLI.
   */
  init(): ICommandDefinition[] {
    console.log("test plugin init")

    let cmdDefs: ICommandDefinition[] = new Array();
    cmdDefs.push(SamplePlugin.instance.commandDefinition);

    return cmdDefs;
  }

  /**
   * This is a method that is expected to be implemented by the main program. Used to check the health of a plugin. If
   * the health of your plugin is bad, please throw an error instead of returning false.
   * @returns {boolean}
   */
  healthCheck(){
    // throw new Error('Broken');
    return true;
  }
}
```

**Note:** The `init` function of a plug-in defines the commands and groups that the plug-in adds to an application. A plug-in cannot introduce command groups that already exist in the base CLI or other installed plug-ins.

### Example Command Definitions (TypeScript)
The following code example shows command definitions for a new command in a plug-in. You must define a `name`, `type`, `description`, and `handler` for each new command:

```TypeScript
import {ICommandDefinition} from "imperative-cli";
import {join} from "path";

/**
 * This file contains the command definition of the 'bar' command 
 * for 'sample-plugin' plugin.
 */
export const barDefinition: ICommandDefinition = {
  name: "bar",
  type: "command",
  description: "dummy bar command",
  handler: join(__dirname, "bar.handler")
};
``` 
# Get Started with the Sample Plug-in
We provide a **sample plug-in** that you can use as a starting point for developing your own plug-ins. See the README.md file in the Sample Plugin GitHub repository for more information on how to build the sample plug-in and install it to a CLI application:

* [Sample Plug-in GitHub Repository](https://github-isl-01.ca.com/brightside/imperative-plugins)

We also provide a **sample CLI application** that you can use to test that your plug-ins work with a basic Imperative CLI Framework application. See the README.md file in the Sample CLI GitHub repository for more information:

* [Sample CLI Application GitHub Repository](https://github-isl-01.ca.com/brightside/imperative-sample)


[The Plugin Management Facility (PMF)]: #The-Plugin-Management-Facility-(PMF)
[Plugin Code Structure]: #Plug-in-Code-Structure
[Get Started with the Sample Plugin]: #Get-Started-with-the-Sample-Plug-in
[Manage Plugins]: https://github-isl-01.ca.com/brightside/imperative-cli/wiki/Manage-Plugins