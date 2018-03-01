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
The following requirements must be met for your plug-in to function:

1. It must:
    1. be an npm package
    1. define an `imperative` configuration property in `package.json`
    1. specify the `main` property of `package.json`
    2. be installed into a supported CLI version if specified.
2. The provided configuration must:
    1. be valid to imperative.
    1. define the following properties:
        - `name`
        - `definitions`
        - `rootCommandDescription`
3. The new plugin group must:
    1. not have a name conflict with other top level groups.
        - This includes groups already added in by other plug-ins.
    3. be a valid command tree.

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
        ]
    }
}
```

### Define the Plug-in NPM Package:
A plug-in requires `name`, `version`, `description`, and `main` parameters to define the Node Package Manager (NPM) package:

See [NPM documentation about package.json](https://docs.npmjs.com/files/package.json) for more information about these properties.

### Define Plug-in Configuration

A plug-in provides its config to Imperative through the `imperative` `package.json` object property. The `imperative` configuration object provided by a plug-in is a subset of the configuration object provided by a base cli.

A plug-in requires the following configuration properties:

- `name` - The name of a new command group.
- `definitions` - The command definitions added by a plug-in.
    - See [Command Definition & Processing] for more information about the `definitions` configuration property
- `rootCommandDescription` - The description of the command group.


A plug-in can optionally specify the following configuration properties:

- `pluginBaseCliVersion` - The version of the CLI application that your plug-in is compatible with.
- `pluginHealthCheck` - The location of your plug-in's health check handler.

More information about these properties can be seen in the `IImperativeConfig` interface.

## Develop a Plug-in Handler

A plug-in must define at least one command and a corresponding handler to be considered valid. The syntax of your plug-in command handler is exactly the same as one that a base CLI application would provide.

See [Command Definition & Processing] for more information about command handlers.

### Example Plug-in Handler (TypeScript)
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

# Get Started with the Sample Plug-in
We provide a **sample plug-in** that you can use as a starting point for developing your own plug-ins. See the README.md file in the Sample Plugin GitHub repository for more information on how to build the sample plug-in and install it to a CLI application:

* [Sample Plug-in GitHub Repository](https://github-isl-01.ca.com/brightside/imperative-plugins)

We also provide a **sample CLI application** that you can use to test that your plug-ins work with a basic Imperative CLI Framework application. See the README.md file in the Sample CLI GitHub repository for more information:

* [Sample CLI Application GitHub Repository](https://github-isl-01.ca.com/brightside/imperative-sample)


[The Plugin Management Facility (PMF)]: #The-Plugin-Management-Facility-(PMF)
[Plugin Code Structure]: #Plug-in-Code-Structure
[Coding Your Plug-in]: #Coding-Your-Plug-in
[Get Started with the Sample Plugin]: #Get-Started-with-the-Sample-Plug-in
[Manage Plugins]: ./Manage-Plugins
[Command Definition & Processing]: ./Command-Definition-&-Processing