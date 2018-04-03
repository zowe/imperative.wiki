In this section, we provide best practices and examples to help you start developing plug-ins:
- [The Plugin Management Facility (PMF)](#the-plugin-management-facility-pmf)
    - [How Plug-in Validation Works](#how-plug-in-validation-works)
    - [How to Validate Your Plug-in Manually](#how-to-validate-your-plug-in-manually)
- [Coding Your Plug-in](#coding-your-plug-in)
    - [Develop a Plug-in Package](#develop-a-plug-in-package)
        - [Define the Plug-in NPM Package:](#define-the-plug-in-npm-package)
        - [Define Plug-in Configuration](#define-plug-in-configuration)
    - [Develop a Plug-in Handler](#develop-a-plug-in-handler)
- [Get Started with the Sample Plug-in](#get-started-with-the-sample-plug-in)

Review the following considerations before you develop a plug-in: 
* We recommend that you develop plug-ins in TypeScript. Alternatively, you can develop plug-ins in JavaScript. Regardless of the language with which you develop plug-ins, the architecture that you define must be robust and plug-ins must be well structured.
* Every plug-in installed in an Imperative CLI Framework application increases the load time of your applications. Consider the size and complexity of your plug-ins during development to minimize load times.

# The Plugin Management Facility (PMF)
The Plugin Management Facility (PMF) is the mechanism that Imperative CLI Framework uses to maintain and validate plug-ins in an application. Understand this mechanism before you develop.

The PMF code is located in [PluginManagementFacility.ts](https://github.com/gizafoundation/imperative-cli/blob/master/packages/plugins/src/PluginManagementFacility.ts)

## How Plug-in Validation Works
To avoid conflicts during plug-in validation, understand how validation works and review the requirements listed in [Coding Your Plug-in](#coding-your-plug-in). The following scenario demonstrates how plug-ins are validated:

1. A user runs a `cli plugins install ` command to install the plug-in to an application.
2. The PMF registers the plug-in in `plugins.json`.
3. A user issues a command from the command line that initializes the application.
4. The PMF verifies that the structure of each plug-in is correct and that plug-in commands do not conflict with existing functionality or with other plug-ins. The PMF logs error messages to a log file during initialization when a plug-in does not integrate with existing functionality. 

**Important!** The PMF does NOT validate the plug-in during installation with the `cli plugins install <pluginName>` command. You must manually validate a plug-in after installation to ensure that it integrates with the application. 

## How to Validate Your Plug-in Manually 
After you install a plug-in to a CLI application, we recommend that you issue the following command to run validation against your plug-in:

`cli plugins validate <pluginName>`

# Coding Your Plug-in
The following requirements must be met for your plug-in to function after you install it to a base application:

1. **The plug-in must:**
    - Be an npm package.
    - Define an `imperative` configuration property in `package.json`.
    - Specify the `main` property of `package.json`.
2. **The configuration that you provide must:**
    - Be valid to Imperative CLI Framework.
    - Define the properties that we list in [Define Plug-in Configuration](#define-plug-in-configuration).
3. **The new plug-in command groups that you define must:**
    - Have unique command group names that do not exist in the base CLI application. This restriction includes command groups that were added previously by other plug-ins.
    - Have a valid command tree structure.

## Develop a Plug-in Package
Review the following elements of `package.json` to understand the required code structure. Use this example as reference when creating your own plug-ins.

**Plugins.json Example:**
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
        ]
    }
}
```

### Define the Plug-in NPM Package:
A plug-in requires `name`, `version`, `description`, and `main` parameters to define the Node Package Manager (npm) package:

See [npm documentation about package.json](https://docs.npmjs.com/files/package.json) for more information about these properties.

### Define Plug-in Configuration

You provide plug-in configuration to Imperative CLI Framework through the `imperative` object property in `package.json`. The `imperative` configuration object for a plug-in is a subset of the configuration object provided by a base CLI application.

You must specify the following configuration properties for a plug-in:

- `name` - The name of a new command group.
- `definitions` - The command definitions (command tree) for the plug-in.
    - For more information about the `definitions` configuration property, see [Command Definition & Processing]. 
- `rootCommandDescription` - A description of the command group that appears in help text.

Optionally, specify the following configuration properties for your plug-in:

- `pluginBaseCliVersion` - The version of the base CLI application that your plug-in is compatible with.
- `pluginHealthCheck` - The location of your plug-in's health check handler.

For more information about these properties, refer to code comments in the `IImperativeConfig` interface.

## Develop a Plug-in Handler

To be considered a valid plug-in, your plug-in must define at least one command and a corresponding handler. 

The syntax for a command handler is the same whether you are developing a plug-in or a CLI application. For more information about command handlers, see [Command Definition & Processing]. 

**Plug-in Handler Example (TypeScript)**:

The following code example shows a basic sample plug-in handler written in TypeScript. Use this example as reference when creating your own plug-ins: 

```TypeScript
import {ICommandHandler, IHandlerParameters} from "imperative-cli";

export default class FooHandler implements ICommandHandler {
  public async process(params: IHandlerParameters): Promise<void> {
    // Insert handler code

    // Example:
    // Write to log file, add a response output, build response
    params.response.log.debug("Invoked sample-plugin foo handler");
    params.response.writeMessage("You have executed the Foo command!");
    params.response.build();
  }
}
```

## Implement Profiles
A plug-in can introduce new profile types to an existing CLI application. Develop profiles for commands in the same way that you develop profiles for an application.

For more information, see [User Profiles](user-profiles.md).

# Get Started with the Sample Plug-in
We provide a **sample plug-in** that you can use as a starting point for developing your own plug-ins. See the README.md file in the Sample Plugin GitHub repository for more information on how to build the sample plug-in and install it to a CLI application:

* [Sample Plug-in GitHub Repository](https://github.com/gizafoundation/imperative-sample)

We also provide a **sample CLI application** that you can use to test that your plug-ins work with a basic Imperative CLI Framework application. See the [README.md](https://github.com/gizafoundation/imperative-sample/blob/master/README.md) file in the Sample CLI GitHub repository for more information:

* [Sample CLI Application GitHub Repository](https://github.com/gizafoundation/imperative-sample)


[The Plugin Management Facility (PMF)]: #The-Plugin-Management-Facility-(PMF)
[Plugin Code Structure]: #Plug-in-Code-Structure
[Coding Your Plug-in]: #Coding-Your-Plug-in
[Get Started with the Sample Plugin]: #Get-Started-with-the-Sample-Plug-in
[Manage Plugins]: ./Manage-Plugins
[Command Definition & Processing]: ./Command-Definition-&-Processing