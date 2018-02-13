Imperative CLI Framework is a command processing system (a command-line interface or CLI) that supports the capability to let you (application developers and systems programmers) architect customized tools using collections of plug-ins and utilities that helps you perform your daily business processes.

* [Create Imperative CLI Projects](#create-imperative-cli-projects)
* [Configure Imperative CLI Projects](#configure-imperative-cli-projects)
* [Configuration File Format](#configuration-file-format)

**More information:**
* [Working with Imperative CLI Framework User Profiles](https://github-isl-01.ca.com/brightside/imperative-cli/wiki/User-Profiles)


# Create Imperative CLI Projects

You create Imperative CLI projects in Node Package Manager (npm) packages. The CLI that you create is published to npm.

To use the Imperative CLI Framework, add Imperative CLI as a dependency, and call the `Imperative.init()` and `Imperative.parse() methods`.

# Configure Imperative CLI Projects

You create command definition documents that define the (command) syntax that your project requires. The configuration object also lets you define other settings that you want to specify for your project. For example, you can specify the configuration profiles that you want to let users to create and use, define the highlighting colors in the project UI, format custom help text, and so on.

The command definition document lets you describe the desired command syntax and any settings that you want to specify, such as any configuration profiles that you want to allow users to create and use, highlighting colors, custom help text formatting, and so on.

You define the command syntax for your project in the Command definition document in a tree-like structure. You construct the definitions fields with an array of the definition trees. Each entry in the array is assumed to be a child tree of the root command. You can nest commands in the trees arbitrarily deep, which can be useful for organizing complex CLIs or CLIs whose syntax is similar to natural language.

You define CLI applications that you implement with the Imperative CLI Framework using the command definition documents. You define the configuration when you initialize Imperative CLI Framework APIs (through `Imperative.init()`), or you can define the configuration in the imperative field of `package.json`. Whether you define the configuration as an argument to `Imperative.init()` or in `package.json`, you can opt to provide a path on the `configurationModule` field of the configuration object. The `configurationModule` should be a `Node.js` javascript file; the default export of which is the full configuration object.

**Example:**
```
{
//...
"imperative" : {
"configurationModule": "lib/configuration.js"
}
//...
}
// lib/configuration.js
module.exports = {
    definitions: [...],
    defaultHome: "~/.mycli",
    primaryTextColor: "green",
  //  ...
}
```
**Example:**
Your CLI is named banana and you issue the command `banana --help`.
The command prints the overall description for your CLI, and the child command groups that are available to banana.

When you issue the command `banana --version`, it prints the current version of your CLI. The following syntax illustrates an example of how to define the functionality.  The example syntax also creates the following commands:

* `banana config list`
* `banana config set`
* `banana config start`
```
{
    "definitions": [{
        "name"    : "config",
        "type"    : "group",
        "description" : "Configure your CLI",
        "children": [
            {
                "name"   : "list",
                "type"   : "command",
                "handler": "path/to/file"
            },
            {
                "name"   : "set",
                "type"   : "command",
                "handler": "path/to/file"
            }, 
            {
                // ...
            }
        ]
    }, 
    {
     "name": "server", "aliases": ["serv"],
     "description": "Manage the CLI's server mode",
     "type": "group",
     "children": [
     { 
        "name" : "start",
        "description" : "Start the server",
        "handler": "path/to/file",
        "options" : [
          "name": "port", "aliases": ["p"]
          "type": "number", 
          "description" : "the port to run the server with",
        ]
      }
     ]
    }]
}
```
You define the handlers by a path in the `handler` property. The handlers load on-demand when you issue the command.

The following features are available on the syntax definition tree:

* Positional arguments with names and help text.
* Support for `--options` that can be described with aliases and help text.
* Advanced syntax validation rules such as conflicting options, implications, regex pattern matching, and more.
* Exposing options for configuration profiles on your commands.
* Example commands.

In a concept that is similar to that of the configurationModule (mentioned above), you can load the command syntax definition trees from `Node.js` javascript files by specifying paths in the `modules` field of the configuration object. You can specify definitions, modules, or both to build your complete command syntax.

# Configuration File Format

You create the configuration files to define profiles, commands, plug-ins, and any other configurations for your project in the form of JSON documents.

**More information:**
* [JSON Responses](https://github-isl-01.ca.com/brightside/imperative-cli/wiki/JSON-Responses)