# Command Responses 
**NOTE**: The content here is not reflected in master until the `command-responses-api` branch is merged.

When a handler is invoked, an instance of `HandlerResponse` is passed to the handler on the command parameters `response` property (see `IHandlerParameters` & `IHandlerResponseApi` for full details).  

The handler response APIs contain all methods required to formulate a command response. 

## Response Console APIs
Handlers should **never** issue console messages directly. Doing so will break the JSON response capabilities of the CLI. For this reason, the `IHandlerResponseApi` contains a `console` property (see `IHandlerResponseConsoleApi` for full details). The console API contains methods that enable the handler to issue log & error messages to the terminal.

**Example Handler With Console Messaging:**
```
export default class HandlerWithMessages implements ICommandHandler {
    public async process(commandParameters: IHandlerParameters): Promise<void> {
        commandParameters.response.console.log("Hello World!");
        commandParameters.response.console.error("Hello Cruel World!");
    }
}
```

## Response Data APIs
If the user requests a JSON response (using `--response-format-json`), additional properties/data can be provided (see `IHandlerResponseDataApi` for full details). A command handler can (optionally) set an API message (a short summary of the command execution/failure) and a data object (containing structured JSON data as a response). For example, a handler may output to stdout a prettified table for the user and place the raw JSON object used to create the table on the data property of the response. The data is not output to the console unless `--response-format-json` is specified. 

**Example Handler With Data:**
```
export default class WithDataObjectHandler implements ICommandHandler {
    public async process(commandParameters: IHandlerParameters): Promise<void> {
        commandParameters.response.data.setMessage("Some data is provided!");
        commandParameters.response.data.setObj({moreData: "hello world!"});
    }
}
```
**Example JSON output from Command:**
```
{
  "success": true,
  "message": "Some data is provided!",
  "stdout": "",
  "stderr": "",
  "data": {
    "moreData": "hello world!"
  }
}
```

## Response Progress APIs
Handlers can create progress bars to display status/progress information to the user (see `IHandlerProgressApi` for full details). 
See [Progress Bars](https://github-isl-01.ca.com/brightside/imperative-cli/wiki/Progress-Bars) for details & examples of creating progress bars.