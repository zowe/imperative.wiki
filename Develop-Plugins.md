You can develop plug-ins for an application that is built on the Imperative CLI Framework to add new functionality. Plug-ins add functionality to a CLI app in the form of new command groups, commands, actions, objects, and options. We provide  best practices and examples in this section to help you start developing plug-ins:
* [The Plugin Management Facility (PMF)]
* [Plugin Code Structure]
* [Get Started with the Sample Plugin]

***Note:** We recommend that you develop plug-ins in TypeScript. The Imperative CLI Framework and the code examples we provide are written in TypeScript. Alternatively, you can develop plug-ins in JavaScript. Regardless of the language you develop with, the architecture you define must be robust and plug-ins must be well structured.*

## The Plugin Management Facility (PMF)

The Plugin Management Facility (PMF) is the mechanism that Imperative CLI Framework uses to maintain and validate plug-ins in an application.

### Plug-in Validation

When a user installs an Imperative CLI Framework plug-in to an application (see [Manage Plugins]), the PMF ~~stores~~ registers the plug-in ~~code~~ in a file named `plugins.json`. The PMF processes the `plugins.json` file every time a user issues a command (which initializes the CLI) in the application. During plug-in installation and CLI initialization, the PMF verifies that the structure of each plug-in is correct and that plug-in commands do not conflict with existing functionality or other plug-ins. The PMF presents error messages during installation ~~or~~ and records errors during initialization if a plug-in does not integrate with existing functionality.

***Note:** Gene, could you provide some notes on when you do and do not receive error messages/conflicts?

Examples of plugin validation issues include:
- The name of the plugin's group conflicts with existing group names.
- The plugin does not have a class named Main.
- A plugin command does not have a 'description' property.
- A plugin command does not have a 'handler' property.

~~### Example of the PMF (TypeScript)~~

### Required structural interface for a plugin (TypeScript)

~~The following code example illustrates how plug-ins are processed with the PMF:~~

The PMF enforces the following interface requirements on every plugin:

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
     * This is called by the PMF and is responsible for
     * returning JSON that can add commands.
     */
    init: () => ICommandDefinition[];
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

## Plug-in Code Structure

Before you begin development, review the basic code structure of an Imperative CLI Framework plug-in. Take care that your code follows a well defined structure so that the plug-in does not interfere with existing CLI functionality. 

***Note:** Every plug-in installed in an Imperative CLI Framework application increases the load time of the application. Consider the size and complexity of your plug-ins during development to minimize load times.*

### Code Requirements
The following are required in your plug-in code:

* A class named `Main`. The PMF expects the `Main` class to be exported so that `require(plugin).Main` can function. 

* A method named `init`. This method returns a JSON definition object containing the plugin command-tree structure. The init function must return an array of command group definitions, representing the set of groups and commands that the plugin provides. 

* A method named `healthCheck`.  This method returns a Boolean status that shows the health-check status of the plugin.


***Note:** What else is useful to know about code structure?


### Example Plugin (TypeScript)

The following code example shows a basic sample plug-in written in TypeScript. This example includes the required pieces of code that we listed under Code Requirements. Use this example as reference when creating your own plug-ins:

```TypeScript
import { 
    ICommandDefinition
    IPluginMain 
} from 'imperative-cli';                       // Imperative CLI Framework
import { someFunction } from 'cli';            // Function provided by a base CLI
import { anotherFunction } from 'npm-package'; // A function provided from a plugin specific package.

export class Main implements IPluginMain {
    constructor() {
        // Do some plugin initialization here
        // Ideally, not much heavy lifting happens here to
        // allow for a much faster initialization process
        console.log('...CONSTRUCTING PLUGIN...');
    }

    init(): ICommandDefinition[] {
        someFunction();
        anotherFunction();

        return [
            {
                name       : 'new-group',
                type       : 'group',
                description: 'Group description',
                children   : [
                    {
                        name       : 'foo',
                        type       : 'command',
                        description: 'Adds a foo'
                    },
                    {
                        name       : 'bar',
                        type       : 'command',
                        description: 'Adds a bar'
                    },
                    // ...
                ]
            }
        ];
    }

    healthCheck() {
        return true;
    }
}
```

***Note:** The `init` function of a plug-in defines the commands and groups that the plug-in adds to an application. A plug-in cannot introduce command groups that already exist in the base CLI or other installed plug-ins.*

***Note:** The typings could have been omitted and the primary plug-in class is not required to be Main. The PMF expects types to have been implemented, but it still needs to verify that they are present.* 

# Get Started with the Sample Plug-in
We provide a sample plug-in that you can use as a starting point for developing your own plug-ins. Refer to the README.md in the Sample Plugin GitHub repository for more information on how to build the sample plug-in and install it to a CLI application:

* [Sample Plug-in GitHub Repository](https://github-isl-01.ca.com/brightside/imperative-plugins)

We also provide a sample CLI application that you can use to test that your plug-ins work with a basic Imperative CLI Framework application. Refer to the README.md in the Sample CLI GitHub repository for more information:

* [Sample CLI Application GitHub Repository](https://github-isl-01.ca.com/brightside/imperative-sample)


[The Plugin Management Facility (PMF)]: #The-Plugin-Management-Facility-(PMF)
[Plugin Code Structure]: #Plug-in-Code-Structure
[Get Started with the Sample Plugin]: #Get-Started-with-the-Sample-Plug-in
[Manage Plugins]: https://github-isl-01.ca.com/brightside/imperative-cli/wiki/Manage-Plugins