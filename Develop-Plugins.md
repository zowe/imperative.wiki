You can develop plug-ins for an application that is built on the Imperative CLI Framework to add new functionality. Plug-ins add functionality to a CLI application in the form of new command groups, commands, actions, objects, and options. We provide best practices and examples in this section to help you start developing plug-ins:
* [The Plugin Management Facility (PMF)]
* [Coding Your Plug-in] 
* [Get Started with the Sample Plugin]

test

**Notes:** 
* We recommend that you develop plug-ins in TypeScript. The Imperative CLI Framework and the code examples we provide are written in TypeScript. Alternatively, you can develop plug-ins in JavaScript. Regardless of the language you develop with, the architecture you define must be robust and plug-ins must be well structured.

* Every plug-in installed in an Imperative CLI Framework application increases the load time of the application. Consider the size and complexity of your plug-ins during development to minimize load times.

## The Plugin Management Facility (PMF)

The Plugin Management Facility (PMF) is the mechanism that Imperative CLI Framework uses to maintain and validate plug-ins in an application. Understand this mechanism before you develop Imperative CLI Framework plug-ins. 

### How Plug-in Validation Works
When a user installs an Imperative CLI Framework plug-in to an application (see [Manage Plugins]), the PMF registers the plug-in in a file named `plugins.json`. The PMF processes the file and performs validation every time a user issues a command (which initializes the CLI) in the application. 

During validation, the PMF verifies that the structure of each plug-in is correct and that plug-in commands do not conflict with existing functionality or with other plug-ins. The PMF presents error messages during validation when a plug-in does not integrate with existing functionality. 

To avoid conflicts during plug-in validation, review the requirements listed in [Plugin](#Plug-in-Code-Structure-and-Requirements)

**Important!** The PMF does NOT validate the plug-in during installation with the `cli plugin install` command. You must manually validate a plug-in after installation to ensure that it integrates with the application. 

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

## Coding Your Plug-in

The following files are required for your plug-in to function:

* `package.json` - The JSON file that defines your plug-in. When a user installs your plug-in, the PMF loads the contents of this file into `plugins.json` in the application.

* `handler.ts` - A Typescript file that enables the functionality for each command in your plug-in.

### Develop a Plug-in Package

Review the following elements of `package.json` to understand the required code structure: 

#### Define the Plug-in:
* `name`
* `version`
* `description`
* `main`

#### Define Command Groups:
* `name`
* `rootCommandDescription`
* `pluginBaseCliVersion`
* `pluginHealthCheck`

#### Define Commands, Actions, and Options:
* `healthCheck` - This method returns a Boolean status that shows the health-check status of the plugin.

#### Define other plug-in properties:
* `configurationModule` - 

#### Example of Plug-in Package (JSON)

The following code example shows a basic sample plug-in in JSON format. The example includes the required pieces of code that we listed under [Code Requirements](#Code-Requirements). Use this example as reference when creating your own plug-ins:

```JSON
{
    "name": "imperative-sample-plugin",
    "version": "1.0.1",
    "description": "Some description",
    "main": "lib/index.js",
    "imperative": {
        "name": "PluginGroupName",
        "rootCommandDescription": "Plugin commands to do great things",
        "pluginBaseCliVersion": "^1.0.0",
        "pluginHealthCheck": "./lib/sample-plugin/healthCheck",
        "definitions": [
            {
                "name": "foo",
                "type": "command",
                "description": "dummy foo command",
                "handler": "./lib/sample-plugin/cmd/foo/foo.handler"
            },
            {
                "name": "bar",
                "type": "command",
                "description": "dummy bar command",
                "handler": "./lib/sample-plugin/cmd/bar/bar.handler"
            }
        ],
        "configurationModule": "lib/imperative/configuration.js",
        ... other imperative properties ...
    },
    ... other NPM properties ...
}
```

**Note:** A plug-in cannot introduce command groups that already exist in the base CLI or other installed plug-ins.

### Develop a Plug-in Handler 

Review the following about handler.ts files to understand the required code structure: 


#### Example Plug-in Handler (TypeScript)
The following code example shows a basic sample plug-in handler written in TypeScript. Use this example as reference when creating your own plug-ins: 

```TypeScript
example of handler here
```

# Get Started with the Sample Plug-in
We provide a **sample plug-in** that you can use as a starting point for developing your own plug-ins. See the README.md file in the Sample Plugin GitHub repository for more information on how to build the sample plug-in and install it to a CLI application:

* [Sample Plug-in GitHub Repository](https://github-isl-01.ca.com/brightside/imperative-plugins)

We also provide a **sample CLI application** that you can use to test that your plug-ins work with a basic Imperative CLI Framework application. See the README.md file in the Sample CLI GitHub repository for more information:

* [Sample CLI Application GitHub Repository](https://github-isl-01.ca.com/brightside/imperative-sample)


[The Plugin Management Facility (PMF)]: #The-Plugin-Management-Facility-(PMF)
[Plugin Code Structure]: #Plug-in-Code-Structure
[Coding Your Plug-in]: #Coding-Your-Plug-in
[Get Started with the Sample Plugin]: #Get-Started-with-the-Sample-Plug-in
[Manage Plugins]: https://github-isl-01.ca.com/brightside/imperative-cli/wiki/Manage-Plugins