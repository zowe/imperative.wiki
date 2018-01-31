This page explains how you develop plug-ins for a CLI that is based on the Imperative CLI Framework. Plug-ins allow you to add new functionality to a CLI in the form of new command groups, commands, actions, objects, and options. We provide code examples and best practices to help you get started.

When you develop plug-ins for a CLI, take care that your code follows a well defined structure so that the plug-in does not interfere with the base CLI functionality.

Every plug-in installed in an Imperative CLI Framework application increases the load time of the CLI. Consider the size and complexity of your plug-ins during development to minimize load times. 

***NOTE:** The Imperative CLI Framework is written in TypeScript, and the code examples provided in this document are written in TypeScript. We recommend that you develop plug-ins in TypeScript, but you can also develop in JavaScript. Regardless of which language you develop with, the architecture you define must be robust and plugins must be well structured.*

## Plugin Management Facility (PMF)

The Plugin Management Facility (PMF) maintains plug-ins in a command line interface (CLI) implemented under Imperative CLI Framework. 

### PMF Typescript Example 

The following TypeScript interface demonstrates how the PMF functions:

```TypeScript
import { CommandDefinition } from 'imperative-cli';

/**
 * Expected interface methods implemented on the Main
 * class. In a TypeScript plugin, it could be specified
 * as `export class Main implements PluginMain`. Nothing
 * is enforcing this though.
 */
export interface PluginMain {
    /**
     * This is called by the PMF and is responsible for
     * returning JSON that can add commands.
     */
    init: () => CommandDefinition[];
}

/**
 * This allows a class typed as PluginConstructor to be
 * initialized with the `new` keyword and that it will be
 * of type PluginMain.
 */
export interface PluginConstructor {
    new (): PluginMain;
}


/**
 * The format of the package root file. This is what needs
 * to be provided when require(plugin) is performed.
 */
export interface PluginRequire {
    /**
     * The main plugin class
     */
    Main: PluginConstructor;
}
```

## Plugins JSON File

Plugins.json is the file that Imperative CLI Framework uses to manage and load installed plug-ins.

The following is an example of the plugins.json file format:

```TypeScript 
/**
 * This type defines the format of the input JSON of
 * plugin.json
 */
interface PluginJSON {
    /**
     * Each plugin should be a key in this object. It can 
     * be assumed that no two plugins will have the same
     * name as that will break the require structure.
     */
    [key: string]: PluginInfo
}

/**
 * This interface defines the information saved within each
 * plugin.
 */
interface PluginInfo {
    /**
     * This is the resolved package name. At this point, any
     * name or path resolving has been done so we will
     * always be able to reload the plugin with this info
     * if needed.
     *
     * Relative paths have been converted to absolute paths.
     *
     * Anything that is not a path is considered to be a
     * normal npm package
     */
    packageName: string;

    /**
     * The installed plugin version. Should be in the
     * semantic versioning format.
     */
    version: string;

    /**
     * The registry where the plugin was installed from.
     */
    registry?: string;
}
``` 

## Plug-in Code Structure

In this section we provide examples of plug-in code structure that you can use to start building your plug-ins.

Similarly to the `main` method in Java, your plug-in must contain and export a `Main` class. The PMF expects the `Main` class to be exported so that a `require(plugin).Main` can be done. 

All plug-ins require a method named `init`, which returns a JSON definition object.


### Example TypeScript Plugin

The following code example shows a basic sample plug-in written in TypeScript. You can use this code example to begin writing your own plug-ins:

```TypeScript
import { 
    CommandDefinition
    PluginMain 
} from 'imperative-cli';                       // Imperative CLI Framework
import { someFunction } from 'cli';            // Function provided by a base CLI
import { anotherFunction } from 'npm-package'; // A function provided from a plugin specific package.

export class Main implements PluginMain {
    constructor() {
        // Do some plugin initialization here
        // Ideally, not much heavy lifting happens here to
        // allow for a much faster initialization process
        console.log('...CONSTRUCTING PLUGIN...');
    }

    init(): CommandDefinition[] {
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
}
```

***NOTE:** The init function of a plug-in defines the commands and groups that a plug-in adds. A plugin cannot specify groups that already exist in the base CLI or other installed plug-ins. 

***NOTE:** The typings could have been omitted and the primary plug-in class is not required to be Main. The PMF expects types to have been implemented, but it still needs to verify that they are present. 

### Simple JavaScript Plugin

The following code example shows the same basic sample plug-in written in JavaScript. You can use this code example to begin writing your own plug-ins:

```JavaScript
const { someFunction } = require('cli');
const { anotherFunction } = require('npm-package');

exports.Main = function() {
    console.log('..CONSTRUCTING PLUGIN...');
    
    // This could have also been done with 
    // exports.Main.prototype.init, but this seems cleaner.
    this.init = () => {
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
}
```
***NOTE:** The init function of a plug-in defines the commands and groups that a plug-in adds. A plugin cannot specify groups that already exist in the base CLI or other installed plugins. 

# Sample Plug-in
This sample plugin is created as a tutorial for developing plugin(s) to be installed to CLI created from Imperative framework.

## Requirements
@todo add requirements here

## Build
Issue the following console command to build the plugin:
```bash
gulp build
```
During plugin development, if you prefer to have Gulp monitor your repository and automatically rebuild your project when a file is altered, then issue the following command:
```bash
gulp watch
```

## Install plugin to Imperative CLI
To install the plugin, issue the following command from the CLI which created from Imperative framework:

```bash
[CLI] plugin install [relative path]/test-plugin
```

## Uninstall plugin from Imperative CLI
To install the plugin, issue the following command from the CLI which created from Imperative framework:

```bash
[CLI] plugin uninstall test-plugin
```

