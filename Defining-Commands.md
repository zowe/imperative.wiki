# Overview
To build an Imperative CLI, you must supply command definitions on the `definitions` or `commandModulesGlobs` properties in the [Imperative configuration document](https://github.com/zowe/imperative/wiki/Imperative-Configuration). 

Detailed documentation for the command definition can be found in the typedoc of the [ICommandDefinition](https://github.com/zowe/imperative/blob/master/packages/cmd/src/doc/ICommandDefinition.ts) interface. 

## Definitions
Command definitions are JSON documents that describe the structure of the commands:
```json
"definitions": [{
        "name": "hello",
        "description": "A sample command",
        "type": "command",
        "handler": "/path/to/handler"
}]
```
Given the example above, if we assume the base CLI executable is `samp`, we can issue our command with:
```
samp hello
```

The `handler` property, must contain a file path to a Node.js `require()`-able module that uses `export default` and implements the [ICommandHandler](https://github.com/zowe/imperative/blob/master/packages/cmd/src/doc/handler/ICommandHandler.ts) interface. 

### Using Module Globs
You can choose to keep command definitions in separate `js` or `ts` files and use the `commandModuleGlobs` property. You can specify file glob patterns that imperative will use to "search" for command definition modules:
```json
"imperative": {
    "productDisplayName": "Example Command Line Interface",
    "commandModuleGlobs": ["**/cli/*.definition!(.d).*s"],
    "rootCommandDescription": "Welcome to the Example CLI",
    "envVariablePrefix": "SAMPLE_CLI"
}
```
In the above example, the glob pattern will match command module names under the `/cli` directory.
## Definition Types
Command definitions can be one of two types:
- Command
  - An issue-able command with a handler 
- Group
  - A command segment that must have children and does not have a handler
Groups are handy for creating nested command segments:
```json
"definitions": [{
        "name": "hello",
        "description": "A sample group",
        "type": "group",
        "children": [{
            "name": "world",
            "description": "A sample command",
            "type": "command",
            "handler": "/path/to/handler"
        }]
}]
```
To issue the `world` command (assuming the CLI executable is `samp`), the user would specify:
```
samp hello world
```
Imperative tries to guide users through the CLI by offering help if a partial command is issued. In our above example, if the user issued:
```
samp hello
```
Imperative would display the help for the `hello` group, which includes the description and the available commands.
