In this section, we provide best practices and examples to help you start developing plug-ins:
- [The Plugin Management Facility (PMF)]
- [Coding Your Plug-in] 
- [Get Started with the Sample Plug-in](#get-started-with-the-sample-plug-in)

Review the following considerations: 
* We recommend that you develop plug-ins in TypeScript. Alternatively, you can develop plug-ins in JavaScript. Regardless of the language with which you develop plug-ins, the architecture that you define must be robust and plug-ins must be well structured.
* Every plug-in installed in an Imperative CLI Framework application increases the load time of your applications. Consider the size and complexity of your plug-ins during development to minimize load times.

# The Plugin Management Facility (PMF)
The Plugin Management Facility (PMF) is the mechanism that Imperative CLI Framework uses to maintain and validate plug-ins in an application. Understand this mechanism before you develop Imperative CLI Framework plug-ins. 

The PMF code is located in [PluginManagementFacility.ts](https://github-isl-01.ca.com/brightside/imperative-cli/blob/master/packages/plugins/src/PluginManagementFacility.ts)

## How Plug-in Validation Works
To avoid conflicts during plug-in validation, understand how validation works and review the requirements listed in [Coding Your Plug-in](#coding-your-plug-in).

1. A user runs a `cli plugin install ` command to install the plug-in to an application.
2. The PMF registers the plug-in in `plugins.json`.
3. A user issues a command from the command line that initializes the application.
4. The PMF verifies that the structure of each plug-in is correct and that plug-in commands do not conflict with existing functionality or with other plug-ins. The PMF presents error messages during validation when a plug-in does not integrate with existing functionality. 

**Important!** The PMF does NOT validate the plug-in during installation with the `cli plugin install <pluginName>` command. You must manually validate a plug-in after installation to ensure that it integrates with the application. 

## How to Validate Your Plug-in Manually 
After you install a plug-in to a CLI application, we recommend that you issue the following command to run validation against your plug-in:

`cli plugin validate <pluginName>`

The command response provides you with details or error messages about how your plug-in integrates with the application. 

# Coding Your Plug-in
The following files are required for your plug-in to function:
* `configuration.ts`: (this is in sample plugin, how does it work with IImperativeConfig.ts?)
* `IImperativeConfig.ts`:  
* `package.json`: The JSON file that defines your plug-in. When a user installs your plug-in, the PMF loads the contents of this file into `plugins.json`: in the application. WHERE IS IT?
* `definition.ts`: A typescript file that defines each command group, command, action, and option. 
* `handler.ts`: A TypeScript file that enables the functionality for each command in your plug-in.

## Develop a Plug-in Package
Review the following elements of `package.json` to understand the required code structure: 

### Example of Plug-in Package (JSON)
The following code example shows a basic sample `package.json`. Use this example as reference when creating your own plug-ins:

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
### Define the Plug-in NPM Package:
A plug-in requires `name`, `version`, `description`, and `main` parameters to define the Node Package Manager (NPM) package:

See [NPM documentation about package.json](https://docs.npmjs.com/files/package.json) for more information about these parameters. 

### Define Command Groups:
A plug-in requires the following parameters to define the command group:
* `name`: The name of a new command group.
* `rootCommandDescription`: The description of the command group for use in auto-generated help text.
* `pluginBaseCliVersion`: The version of the CLI application that your plug-in is compatible with.
* `pluginHealthCheck`: The location of the health check file for the command group. A health check file contains code that verifies that your plug-in works correctly.

### Define Commands, Actions, and Options:
A plug-in requires the following parameters to define a command, action, or option:
* `name`- The name of a command, action, or option in the new command group. 
* `type`- ???????? command, action, option????
* `description`- The description of the command, action, or option for use in auto-generated help text.
* `handler`- The location of the handler.ts file that enables functionality of the command, action, or option.

### Define Other NPM Properties:
* `configurationModule` - define this

## Develop a Plug-in Handler 
Review the following about `handler.ts` files to understand the required code structure: 

**Are there any special considerations? **

### Example Plug-in Handler (TypeScript)
The following code example shows a basic sample plug-in handler written in TypeScript. Use this example as reference when creating your own plug-ins: 

```TypeScript
import {ICommandHandler, IHandlerParameters} from "imperative-cli";

export default class FooHandler implements ICommandHandler {
  public async process(params: IHandlerParameters): Promise<void> {
    console.log("Invoked sample-plugin foo handler");
    
    params.response.build();
  }
}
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